# Claude-Cage 二次开发

- origin 为 zhaopanp1/Claude-Cage，上游为 Lee-xeo/Claude-Cage。
- 开工前检查 git status -sb 和 git remote -v，保留用户未提交的改动。
- 默认开发分支为 develop。小改动可在 develop 完成，独立功能从最新 develop 创建 feature/<name>，修复使用 fix/<name>。PR 指向本仓库 develop。
- main 仅跟踪上游 main。禁止在 main 开发、提交本地配置、强推或重置历史。若当前位于 main，先安全切换至 develop 或相应工作分支。
- 定时同步只快进 main。发生分叉时停止并报告。需要引入上游更新时，从 develop 建立集成分支，合并 origin/main，解决冲突并测试后向 develop 提 PR。保留本仓库的同步配置。
- 修改后运行相关测试，说明改动、验证结果、未验证项与回滚方法。禁止提交凭据、代理密码和本地账号数据。
