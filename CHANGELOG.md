# Changelog

## 0.9.0 — 2026-12-10

- **冲突按内容判定，不按时间**（[`docs/sync-and-diff.md`](docs/sync-and-diff.md)）：修改时间会骗人，复制、重存、补时间戳都会让它变，内容却可能一字未改。改为两步——先用文件编号逐条查元数据确认“那个文件到底在不在”（列目录分页截断会伪造“云端已删”），再把云端那份下载下来按字节、按行集合比：相同即解除，云端是本机子集则覆盖上传不丢内容，各有新增才算真冲突、两份都留。
- **长任务要脱离会话跑**（[`docs/automation.md`](docs/automation.md)）：全量镜像动辄几小时，挂在对话窗口的子进程会随窗口关闭一起消失，日志停在半批、锁文件留着死 PID。改为用计划任务 / `setsid` / `nohup` 起进程，锁文件记 PID 且取锁前先探存活（已死就接管，不用人工删锁）；判断“还在干活”看日志新行、暂存目录新增和 CLI 调用，不看 CPU。

## 0.8.0 — 2026-12-10

- **定时任务按结果验收**（[`docs/automation.md`](docs/automation.md)）：新增每日审计任务，只认日志行、退出码和云端回读到的文件编号，不看任务状态里的“就绪”。心跳按日期逐行记，缺日即未完成，第二天补跑时把漏掉的日期一起补记。
- **登记表写入前校验规模**（[`docs/sync-and-diff.md`](docs/sync-and-diff.md)）：新表不足旧表一半且旧表本身有几百条以上时停写，旧表另存一份再报错。防的是“读表路径写错读成空、收尾直接落盘”把凭据清空，导致下次同步全量重传。
- **补传兜底**：整轮镜像跑完后自动列一遍“本机有、登记表没有”的路径，逐个补；单个目录补传要按文件展开，而不是按目录前缀申请。
- **暂停开关与重名闸门**沿用 0.7.0 的口径：按类型 / 按路径两类开关文件撤掉即恢复；重名只拦“重名且未登记的文件”，已登记的按编号覆盖同一份。

## 0.7.0 — 2026-12-10

- **云节点纳入归档与同步**（[`docs/cloud-node.md`](docs/cloud-node.md)）：把容器 / 云主机 / 远程开发机当第三台设备，定位是工作副本而不是存储层，成果一律推到私有仓与云盘才算存在，且只出不进。
- **运行时快照与技能对齐**：平台会按创建时的快照重建技能目录，导致「仓库改了、云节点还是旧的」。改为以仓库为唯一权威，按文件哈希单向对齐，覆盖前备份、只增改不删、目标独有只登记，并挂在每轮归档前面自动跑。
- **重启自愈**：容器重建后 `/etc/cron.d` 与 cron 守护都会丢。启动脚本改为幂等恢复（重装任务文件、拉起守护、拉起常驻循环），并并进开工自检；所有归档入口共用 `flock` 锁，重复触发自动跳过。
- **入口只留一个**：写死长期凭据的 HTTP 脚本会因 token/目录失效整批失败（报「父节点不存在」）。入口统一走官方 CLI + 本人登录态，脚本本身也收进仓库，避免只存在于运行目录、重建即丢。
- **暂停开关**：按类型（如视频）和按路径（个别超出单文件上限的文件）两个显式开关文件，撤掉即恢复；定时任务走同一脚本自动生效，不为一个文件改代码。
- **重名闸门收窄**：长期并发上传会在云端留下同名目录副本。闸门改为只拦「重名且未登记的文件」；已登记的按编号覆盖同一份，重名目录副本不删不移只登记。
- **三端责任不变**：云节点负责自己的产出推到主存储，本地两台负责各自 push 与 pull；一批完成仍要三处证据。

## 0.6.0 — 2026-12-09

- **分区与归档治理成文**（[`docs/workspace-layout.md`](docs/workspace-layout.md)）：内核目录固定（`config` / `memory` / `handoff` / `logs` / `tools` / `workflows` / `skill` / `程序`），用户材料一区一职（个人工作区 / 个人知识库 / 个人数据库 / 对话归档 / 私密 / 99-迁移备份）；根目录只留 6 个入口文件，靠 `workflow_gate.py` 在提交前拒绝越界路径；中间过程进 `.local/workshop/`，定稿即清。
- **归档完整性写成硬规则**：一批完成 = 本机有文件 + Git 提交号远端回读 + 云盘文件 ID 与哈希回读，缺一项记未完成；不许用一端代表另一端。
- **范围口径**：除“个人隐私”目录外全传（含音视频、成片与素材、客户名单）；密钥与凭据默认留本机，用户在首次设置里明确选 `sync_credentials=include` 并二次确认后才随云同步；技术缓存不传。
- **云端为结构权威、设备平级**：结构与命名认云端，内容方向只看哪边新；每台设备都跑 push 与 pull，“另一台应该有”不算证据。
- **心跳与补漏**：每轮写一行心跳，缺日视为未做；关机错过的按任务登记表日期差补记并标“补记·原当日未留痕”；定时任务设开机补跑与不重叠。
- **缺口优先于冲突**：云端删了、本机还在的，默认当作归档缺口补传回去并留记录；只有用户明确列入保留清单的才保持删除；云端不见了也不许删本机。
- **积压大时先传后比**：先列云端树，在“只看云端修改时间”的守卫下上传积压，再跑完整三方比对；守卫对“云端修改时间在本轮之前动过”的文件照旧不放行，先传不是给覆盖开绿灯。

## 0.5.0 — 2026-11-18

- **Platform-agnostic archive orchestrator** (`skill/archive-orchestrator/`): a new vendor-neutral skill that coordinates archiving across every AI you use — Claude, Codex, Cursor, WorkBuddy, Doubao (regular and work modes), Tongyi Qianwen Office, and web ChatGPT/Claude. It covers the one-way boundary for cloud environments (push only, never pull business data back), retention tiers, three-layer deduplication, diff-before-overwrite, source metadata headers, capacity budgeting, reliable scheduling with restart self-healing, and a coverage self-check. No personal accounts, tokens, or directory identifiers are included.
- **Full-platform support made explicit**: both READMEs now state clearly that the framework is not limited to Claude/Codex and works with WorkBuddy, Doubao, Tongyi Qianwen Office, and other desktop, web, and mobile AIs. Any AI that reads local files or sends requests can take over.
- **Plain-chat capture note**: the docs now distinguish work-mode sessions (local trace available) from regular chat windows that are often not stored locally and require UI/API capture, so work-mode exports cannot be mistaken for full coverage.
- **Skill index updated** (`skill/README.md`): registers the new archive-orchestrator skill alongside the cloud-write guard.
- **Scope boundary**: work-specific skills (e.g. customer screening) remain private and are intentionally not published; only generic, reusable skills ship in this public template.

## 0.4.0 — 2026-11-06

- **Private-repository mode** (`init_workspace.py --private-repo`): your `.personal/` text state can be committed to your own private repository so any device or web AI can pick it up; originals (`.personal/files/`) and local-only folders stay out of Git.
- **Daily automation** (`install_schedule.py`): Windows Task Scheduler or cron; archive refresh twice a day, change trace every 10 minutes, optional private-repo auto-sync and cloud-drive sync.
- **Verbatim chat archive** (`chat_archive.py`, `refresh.py`): export local Claude Code / Codex / WorkBuddy sessions to Markdown with attachments, idempotent, plus a generated index and a stale-memory report.
- **Git-style sync** (`sync.py`, `auto_sync.py`): pull before push, three-way merge, unresolved files kept locally and listed, no force-push, read-back verification.
- **Recommended storage stack** (all replaceable, all your own accounts): private GitHub repo for program and state + Feishu/Lark Drive as the main file library + Google Drive as secondary store / web-AI inbox + optional backup client.
- **Feishu sync** (`feishu_sync.py`): official Feishu CLI with your own login, baseline registry, three-way plan, keep-both conflicts, never deletes in the cloud, plan-and-approve before the first write.
- **Cloud drive sync** (`cloud_sync.py`): rclone bisync with keep-both conflicts, mass-delete stop, and private-folder filters.
- **Leak guards** (`upload_check.py`, `workflow_gate.py`, `install_git_hooks.py`): push only to the registered private remote, optional GitHub visibility check, secret / ID / private-folder / large-file scanning; optional task-card gate.
- **Change trace** (`trace_changes.py`): append-only change ledger per device.
- **Protocol**: `AGENTS.md` rewritten in Chinese with the seven working rules, the three archive commands, the git-style diff rule, storage roles, G0–G6, and the skill-pointer pattern; new templates for task cards, work logs, handoffs, and open loops.
- **Docs**: new README with diagrams, anywhere-access, automation, sync-and-diff, and skills guides. `README.md` is now Chinese; English moved to `README.en.md`.
- **Removed** `tools/session_archive.py` (the Claude-only SessionEnd draft script wrote to the old `logs/` and `handoff/` layout); `chat_archive.py` + `refresh.py` replace it and cover every supported AI.
- **Support page**: payment QR codes and the contact email were removed; history was squashed into a single clean commit.

## 0.3.0 — 2026-09-27

- **Memory router refactored**: no longer a rigid short-term → long-term → raw-history pipeline. The router now decides what to look up based on the information the task needs: current session context (already in Working Context), long-term memory (continuously maintained state), or historical sources (semantic recall + source verification). State and evidence can be queried in parallel.
- **Session archive auto-draft**: `tools/session_archive.py` now extracts the last few user messages and today's changed files, appending a draft state summary to the handoff file. Marked as "pending confirmation" so the agent can refine it next session.
- **End-of-session distillation rule**: every session end must check for new open loops, update the handoff draft, distill new long-term facts into memory files, and verify precise facts against source files. No longer assumes an external editor's SessionEnd hook will run.
- **Trigger-based closing**: the full closing flow triggers on end-of-session keywords ("done", "wrap up", "that's it"). A daily cron task serves as backup.
- **Text-first storage**: audio/video transcribed to text before archiving; images not stored by default (text extraction only).
- **fastembed dependency note**: `requirements-memory.txt` now requires fastembed; the archive script gracefully skips semantic indexing if the dependency is missing.

## 0.2.0 — 2026-09-19

- Added optional local semantic indexing and recall for the Git-ignored private workspace.
- Kept source files authoritative and the SQLite index disposable, local, and excluded from Git.
- Added tests, bilingual setup/privacy guidance, and visible PayPal/Alipay support options.

## 0.1.0 — 2026-09-15

- First public-template candidate.
- Added a vendor-neutral entry protocol, private workspace initializer, project registry, layered state model, and session workflows.
- Separated public framework, private user data, and device-local configuration.
- Added privacy, multi-device, community, security, and support documentation.
