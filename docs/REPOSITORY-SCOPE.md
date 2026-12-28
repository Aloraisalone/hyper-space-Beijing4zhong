# 北京四中公开版源码范围

仓库包含校园应用、场景与角色素材、Base 后端、构建与测试工具及部署模板。运行环境需要单独配置，详见[部署说明](DEPLOY-SIZHONG.md)。

## 排除的数据

- `.local`、`.private-inputs`、`.tooling`、原始`sources`、运行配置、密钥、Cookie/Token、数据库、用户会话、聊天、存档和备份。
- 根目录及Base的历史`evidence`正文、日志、截图、测试运行产物和开发机器路径记录。
- 用户上传的图纸、原始运营文件、私有转换稿和个人资料；保留通用导入代码与原创虚构示例。
- 完整交付ZIP、`node_modules`、模型权重、Hermes源码缓存及uv安装轮子。公开依赖保留固定来源、版本、许可证和哈希，可由工具恢复。

虚构测试账号标识、明确的`.invalid`/`example`邮件、占位密码、回环地址和公开校园资料/照片署名属于测试/公开来源。正式校方、组织和合作方资料须在部署后由负责人录入。

## 源码校验

在干净检出中使用 `node scripts/verify-source.mjs` 校验 `SOURCE-MANIFEST.json` 中的文件。维护者在审查所有输入后可用 `python3 scripts/pack-sizhong.py --source-manifest` 更新清单。请核对文件列表与 Git 一致，排除私有数据、运行日志和未跟踪文件。

Base 原始清单、UW 源码清单与海淀功能审计各自对应历史交付。当前北京四中验证见[交接记录](../HANDOFF.md)。

## 依赖和许可证

`SOURCE-DEPENDENCIES.json`只列3个固定公开依赖；恢复工具逐文件验证体积与SHA-256，遇到已存在的不同文件直接停止，不覆盖。

本次发布不改变Base的MIT、NodeBB等组件的原有许可。原许可证、源码锁、图片署名与来源清单保留。项目自有代码和原创素材采用 MIT 许可证。
