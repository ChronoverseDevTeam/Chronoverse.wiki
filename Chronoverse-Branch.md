# 1. 概述

Chronoverse 采用集中式存储，所有文件在服务端拥有唯一的 Depot Path（类似 Unix 文件系统）。为了支持并行开发，引入“分支”概念。分支本质上是对 Depot 目录的标签，并通过分支映射（Branch Mapping）定义不同分支间的文件对应关系。

本设计强调结构一致性与操作确定性，放弃传统的三方文本合并，采用基于投影的覆盖式合并，特别适配二进制资产（图像、音频）的开发流程。

# 2. 全局示例

为了贯穿全文解释，定义如下 Depot 初始状态：

``` Plaintext
//depot
  └── /project_alpha
      ├── /main              <-- [分支标记: main] (主干)
      │   ├── /src
      │   │   └── player.c
      │   └── /assets
      │       └── logo.png
      └── /dev_v1            <-- [分支标记: dev_v1] (开发分支)
          ├── /source        <-- (对应 main/src)
          │   └── player.c
          └── /art           <-- (对应 main/assets)
              └── logo_new.png
```

# 3. 核心概念

## 3.1 分支 (Branch)

* 定义：一个被赋予“分支标签”的 Depot 目录。
* 约束：对于任意 Depot Path，其所有父级目录中，至多只能有一个被标记为分支。
* 示例：由于 `//depot/project_alpha/main` 是分支，则 `//depot/project_alpha/main/src` 不可被标记为分支，`//depot/project_alpha` 也不可被标记为分支。

## 3.2 映射 (Mapping)

* 定义：描述两个分支之间目录结构的投影关系。
* 存储：映射表存储在服务端，是分支元数据的一部分。

# 4. 映射三公理

任何有效的映射表必须同时满足以下三点：

1. 穷尽性 (Exhaustiveness)
    * 一个分支现存的所有目录必须能通过映射规则找到在另一个分支的目标位置。
    * 示例：如果 main 分支有 `/src` 和 `/assets`，则 `main` <-> `dev_v1` 的映射表中必须包含这两个目录（或其父目录）的去向。同样，如果 `dev` 分支有 `/source` 和 `/art`，则映射表中也必须包含这两个目录（或其父目录）的去向。
2. 无歧义性 (Unambiguity)
    * 一个分支的任意两个被映射目录，映射到另一分支后，不能存在父子关系（即目标路径不能重叠或嵌套）。
    * 示例：如果 `main/src` 映射到 `dev_v1/source`，那么 `main/assets` 不能映射到 `dev_v1/source/sub_folder`。
3. 单一性 (Singularity)
    * 一个分支的任意两个被映射目录，在原分支本身不能存在父子关系（即不能重复映射已被包含的子树）。
    * 示例：如果建立映射规则 `main` <-> `dev_v1`，则不能再单独建立 `main/src` <-> `dev_v1/source` 的规则，因为前者已经包含了后者。

# 5. 基础操作规范

## 操作 1：标记分支 (Mark Branch)

* 将一个未受分支管辖的目录标记为新分支。

## 操作 2：拉出新分支 (Fork)

* 语义：新建目录 -> 标记为分支 -> 建立初始映射 -> 复制文件。
* 示例：
    * 用户请求从 `main` 创建 `feature_ui`。
    * 指定目录 `//depot/project_alpha/feature_ui`。
    * 定义映射：
        * `.../main/src` <-> `.../feature_ui/src`
        * `.../main/assets` <-> `.../feature_ui/ui_assets` (重命名目录)
    * 系统执行文件复制。

## 操作 3：分支合并 (Merge)

* 语义：将源分支（Source）的文件，经由映射投影，覆盖到目标分支（Target）。
* 路径计算：仅支持直接映射。
    * 若 A->B 有显式映射，使用显式映射。
    * 若 A->B 无显式映射，使用默认映射（即相对路径保持不变）。
    * *注意* ：若 A->B，B->C，用户试图 A->C 合并，必须先建立 A->C 的直接映射（可由工具辅助推导，但存储必须是直接的）。
* 黑名单机制 (Exclusion)：
    * 引入 `BLACK_LIST(Source -> Target)`。
    * 在合并时，位于黑名单内的文件/目录将被跳过，不执行覆盖。
* 示例：
    * `main` 合并到 `dev_v1`。
    * 系统读取映射：`src` <-> `source`。
    * `main/src/player.c` 覆盖 `dev_v1/source/player.c`。

## 操作 4：建立/修改映射 (Map Management)

* 语义：用户手动调整分支间的目录对应关系。
* 强制维护原则 (Pre-commit Maintenance)：
    * 当在分支 A 新增文件 `new_file` 时，如果该文件的父目录尚未被包含在到 B 的映射规则中，用户必须先更新 A->B 的映射表，确立 `new_file` 在 B 中的位置，才能提交该文件。
    * 示例：用户在 `main` 下新建 `//depot/project_alpha/main/docs/readme.txt`。
        * 此时 `docs` 目录未被映射到 `dev_v1`。
        * 系统拒绝提交，直到用户更新映射表：添加 `main/docs` <-> `dev_v1/documentation`。
        * 提交成功。

# 6. 关键设计决策说明
## 6.1 为什么不支持三方合并？
Chronoverse 面向由于二进制资产较多或流程严格的场景，三方合并（3-way Merge）在处理图片、音频或非文本格式时意义有限且风险不可控。

## 6.2 默认映射的作用
用于处理临时性或同构分支的合并（如 `release_1.0` -> `release_1.0_fix`），减少用户配置负担。仅当目录结构完全一致时推荐使用。