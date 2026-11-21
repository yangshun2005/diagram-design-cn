# 第三方许可证

图表设计技能本身采用 MIT 许可证（见 [`LICENSE`](LICENSE)）。它捆绑了以下第三方来源的内容，按各自许可证再分发。

## Tabler Icons

- **许可证：** MIT
- **上游：** https://github.com/tabler/tabler-icons
- **使用位置：** `skills/diagram-design/references/primitive-icons.md` 和 `skills/diagram-design/assets/icons.html` 中的描边图标（类别：Compute、People、Network、Data、Kubernetes、Action、DevOps，以及 Docker、Terraform、AWS、Azure、GitHub 的描边品牌轮廓）。

MIT 许可证全文见 https://github.com/tabler/tabler-icons/blob/main/LICENSE。

## Simple Icons

- **许可证：** CC0 1.0 Universal（公有领域贡献）
- **上游：** https://github.com/simple-icons/simple-icons
- **使用位置：** `skills/diagram-design/references/primitive-icons.md` 和 `skills/diagram-design/assets/icons.html` 中的填充品牌剪影（Kubernetes、Google Cloud、PostgreSQL、Nginx、Gitea、Keycloak、MinIO、Apache NiFi、Apache Airflow、Trino、Apache Superset、Jupyter、Python、R）。

CC0 贡献声明全文见 https://github.com/simple-icons/simple-icons/blob/develop/LICENSE.md。

## log-z/logos

- **许可证：** MIT
- **上游：** https://github.com/log-z/logos/tree/main/website-logos
- **使用位置：** Simple Icons 或 Tabler 未收录的填充品牌剪影——目前为 MySQL、Redis 和 StarRocks。源 SVG 为 100×100，内嵌 `<style>` 和基于 class 的填充；构建脚本会剥离 style 块，并将 class 引用改写为 `currentColor`，以保持单色一致。

MIT 许可证全文见 https://github.com/log-z/logos/blob/main/LICENSE。

## Devicon

- **许可证：** MIT
- **上游：** https://github.com/devicons/devicon
- **使用位置：** `scripts/vendor/icons/devicon/` 中的 RStudio 和 SPSS 图标。

MIT 许可证全文见 https://github.com/devicons/devicon/blob/master/LICENSE。

## Instrument Serif

- **许可证：** SIL Open Font License 1.1
- **上游：** https://github.com/Instrument/instrument-serif
- **使用位置：** 插件 Logo（`assets/logo.svg`、`assets/logo.png`、`assets/composer-icon.png`），其中包含 Instrument Serif Italic 小写字母 "d" 的轮廓。未捆绑字体文件。

许可证全文见 https://github.com/google/fonts/blob/main/ofl/instrumentserif/OFL.txt。

## 单独获取的图标

`scripts/vendor/icons/url/` 目录包含单独获取的图标：SAS，来自 [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:SAS_logo_horiz.svg)（公有领域）；Stata，来自 [IcePanel Technology Icons 集合](https://icon.icepanel.io/Technology/svg/Stata.svg)，经 techicons.dev 发布。其来源记录于此；这些产品标识的使用受下方商标说明约束。

## 商标

品牌 Logo 仍为其各自所有者的商标。将其纳入本图标集仅用于文档和示例用途。本仓库中出现品牌标识不代表背书、赞助或关联关系。