# x-kernel 贡献归档（gitee openkylin/x-kernel）

截至 2026-12-10，本归档中有 **9 个 PR 已合入 openKylin x-kernel 上游 `main`**。

作者：[youyi-x（GitHub）](https://github.com/youyi-x) · [xyy12589865（Gitee）](https://gitee.com/xyy12589865)

本仓库是其向 [openkylin/x-kernel](https://gitee.com/openkylin/x-kernel) 提交的全部 Pull Request 归档，
**无论是否已并入上游**，每个 PR 都保留完整补丁（可直接 `git apply`）。

生成方式：逐 PR 从 Gitee 取 `https://gitee.com/openkylin/x-kernel/pulls/<编号>.diff`，原样保存；
合入状态以 Gitee PR 为准，合并提交在上游 `main` 的历史中核对。

## English overview

This repository archives patches submitted by youyi-x to [openKylin x-kernel](https://gitee.com/openkylin/x-kernel). **Nine pull requests have been merged upstream**, covering Linux-compatible DRM/KMS, virtio-gpu capability queries, AArch64 ELF loading, physical-page mapping accounting, procfs supplementary group reporting, ext4/JBD2 journal writes, and TCP keepalive. The table links to each original Gitee PR and its archived patch.

## 总览

| PR | 标题 | 状态 | 源分支 | 文件数 | 上游合并提交 | 补丁 |
|---|---|---|---|---|---|---|
| [!1035](https://gitee.com/openkylin/x-kernel/pulls/1035) | aarch64: allow EL0 reads of CTR_EL0 (clear SCTLR_EL1.UCT/UCI) | closed | `pr-a-aarch64-sctlr-uct-uci` | 1 | — | [patch](patches/!1035-aarch64-sctlr-uct-uci.patch) |
| [!1039](https://gitee.com/openkylin/x-kernel/pulls/1039) | io/drmdevice: legacy ADDFB, MODE_CURSOR and SET_CLIENT_CAP semantics | merged | `pr-b-drm-legacy-modeset` | 6 | `1614cdf2 (2026-10-18)` | [patch](patches/!1039-drm-legacy-modeset.patch) |
| [!1049](https://gitee.com/openkylin/x-kernel/pulls/1049) | net/knet: accept TCP_KEEPIDLE, TCP_KEEPINTVL and TCP_KEEPCNT | closed | `pr-c-tcp-keepalive` | 4 | — | [patch](patches/!1049-knet-tcp-keepalive.patch) |
| [!1050](https://gitee.com/openkylin/x-kernel/pulls/1050) | io/drmdevice: implement MODE_SETPROPERTY and MODE_OBJ_SETPROPERTY | merged | `pr-g-drm-set-property` | 5 | `8fd7a457 (2026-10-18)` | [patch](patches/!1050-drm-set-property.patch) |
| [!1058](https://gitee.com/openkylin/x-kernel/pulls/1058) | fs/boot: mount tmpfs with the modes Linux uses (1777 for /dev/shm and /tmp) | closed (not merged) | `pr-d-tmpfs-modes` | 1 | — | [patch](patches/!1058-boot-tmpfs-modes.patch) |
| [!1059](https://gitee.com/openkylin/x-kernel/pulls/1059) | io/drmdevice: implement GEM_CLOSE and MODE_CLOSEFB | merged | `pr-f-gem-close-closefb` | 5 | `731fe7cc (2026-10-19)` | [patch](patches/!1059-drm-gem-close-closefb.patch) |
| [!1580](https://gitee.com/openkylin/x-kernel/pulls/1580) | fix(kext4): fall back to single-block journal writes on allocation failure | merged | `fix/t26-jbd2-fallible-batch` | 4 | `7d6b004b8 (2026-12-07)` | [patch](patches/!1580-kext4-jbd2-low-memory.patch) |
| [!1581](https://gitee.com/openkylin/x-kernel/pulls/1581) | fix(arm64): allow high ELF load segments below the fixed heap | merged | `fix/t26-arm64-elf-layout` | 2 | `79c3ca672 (2026-12-07)` | [patch](patches/!1581-arm64-high-elf.patch) |
| [!1582](https://gitee.com/openkylin/x-kernel/pulls/1582) | feat(procfs): expose supplementary groups in task status | merged | `feat/proc-status-groups` | 4 | [`9684776a6`](https://gitee.com/openkylin/x-kernel/commit/9684776a634ff9ebff5baea419aa78448eee8efb) (2026-12-09) | [patch](patches/!1582-proc-status-groups.patch) |
| [!1583](https://gitee.com/openkylin/x-kernel/pulls/1583) | feat(mm): account for user mappings of physical pages | merged | `feat/user-page-mapcount` | 12 | `83a46bf5a (2026-12-07)` | [patch](patches/!1583-user-page-mapcount.patch) |
| [!1584](https://gitee.com/openkylin/x-kernel/pulls/1584) | fix(drm): copy available virtio-gpu capset prefix into larger user buffers | merged | `fix/virtgpu-capset-buffer-size` | 8 | `d6033d6ba (2026-12-07)` | [patch](patches/!1584-virtgpu-capsets.patch) |
| [!1585](https://gitee.com/openkylin/x-kernel/pulls/1585) | fix(knet): allow updating TCP_KEEPIDLE before connect when keepalive is enabled | merged | `fix/tcp-keepidle-before-connect` | 6 | `c0ecd2b6c (2026-12-07)` | [patch](patches/!1585-tcp-keepidle.patch) |
| [!1586](https://gitee.com/openkylin/x-kernel/pulls/1586) | fix(drm): allow 32 MiB dumb scanout buffers while keeping blob and cross-card limits | open | `fix/drm-hidpi-scanout-buffers` | 5 | — | [patch](patches/!1586-drm-hidpi-scanout.patch) |
| [!1587](https://gitee.com/openkylin/x-kernel/pulls/1587) | feat(procfs): report resident user memory in stat rss and status VmRSS | open | `feat/proc-status-vmrss` | 22 | — | [patch](patches/!1587-proc-status-vmrss.patch) |
| [!1588](https://gitee.com/openkylin/x-kernel/pulls/1588) | feat(mm): implement process_vm_readv syscall and safe cross-aspace read | open | `feat/process-vm-readv` | 12 | — | [patch](patches/!1588-process-vm-readv.patch) |
| [!1589](https://gitee.com/openkylin/x-kernel/pulls/1589) | feat(procfs): add read-only `/proc/<pid>/mem` with open-time attach check | open | `feat/proc-pid-mem-ro` | 24 | — | [patch](patches/!1589-proc-pid-mem-ro.patch) |
| [!1595](https://gitee.com/openkylin/x-kernel/pulls/1595) | feat(procfs): report resident and proportional memory in smaps_rollup | draft | `feat/proc-smaps-rollup` | 15 | — | [patch](patches/!1595-proc-smaps-rollup.patch) |

## 说明

- 上表列出已合入 PR 的上游提交。**!1039 / !1050 / !1059** 使用 squash 合并。
- **!1035** 于 2026-12-03 关闭。上游评审确认相关 AArch64 变更已由 [!1113](https://gitee.com/openkylin/x-kernel/pulls/1113) 完成。
- **!1049** 于 2026-11-02 关闭。维护者基于当时的 `main` 重新实现相关 TCP keepalive 选项，后续 [!1211](https://gitee.com/openkylin/x-kernel/pulls/1211) 已合入。
- **!1058 已关闭**：复核确认其在当前 main 上是空操作（tmpfs 根 inode 在基线 `d3a6ec9` 就已按 `0o1777` 构造），故未合入。
- 补丁文件是 PR 相对其 base 的完整 diff，应用示例：
  ```sh
  git clone https://gitee.com/openkylin/x-kernel.git
  cd x-kernel && git checkout <PR 的 base 提交>
  git apply /path/to/patches/!1050-drm-set-property.patch
  ```
- 每个 PR 的完整讨论、CI 记录与复审意见见对应 Gitee 链接。
- **!1580–!1586** 的归档补丁基线为 `c636faa3573205a76c18c61b0b8fe023adf65f26`。合入状态和合并提交见总览。

### 新补丁的应用基线

四份 Gitee 原始 diff 均已在各自基线上回放，回放生成的文件树与归档时的 Gitee 源提交一致。

| PR | 应用基线 | 归档的 PR 源提交 |
|---|---|---|
| !1587 | `83a46bf5a1676777fa836fede6e116e1810ca1d0` | `0e6f08235` |
| !1588 | `7f0ac1615b36a626691255c83676b6f3dd53a6a5` | `43d2bfddb` |
| !1589 | `83a46bf5a1676777fa836fede6e116e1810ca1d0` | `55c32aad6` |
| !1595 | `b541cd98a5dd75399b67a829931396a3b11963f4` | `c8a991a55` |

!1589 的整份 diff 已包含基于其应用基线的跨进程读取依赖，在该基线直接应用 !1589 即可。

## 各 PR 一句话说明

- **!1035** — 提案允许 AArch64 EL0 读取 `CTR_EL0` 并执行缓存维护指令，以解决 libgcc 缓存同步路径的用户态 SIGILL。
- **!1039** — 补齐 legacy 模式设置路径：`ADDFB`(0xAE)、`MODE_CURSOR`/`CURSOR2`、`SET_CLIENT_CAP` 语义、`CREATE_DUMB` 接受 24bpp、`DIRTYFB` 未知 fb 返回 `ENOENT`，并附用户态 ABI 回归包。
- **!1049** — `net/knet` 接受 `TCP_KEEPIDLE`/`TCP_KEEPINTVL`/`TCP_KEEPCNT`，其中 `KEEPIDLE` 真正接到 keep-alive 定时器。
- **!1050** — 新增 `MODE_SETPROPERTY`(0xAB) 与 `MODE_OBJ_SETPROPERTY`(0xBA)，按 Linux errno 语义实现，带 `abi-tests/drm-set-property` 回归包与提交串行化（`commit_lock`）。
- **!1058** — `fs/boot` 在挂载 tmpfs 后设置 `/dev/shm`、`/tmp` 为 `1777`（结论：现代 main 上等价空操作，PR 关闭）。
- **!1059** — 新增 `GEM_CLOSE`(0x09) 与 `MODE_CLOSEFB`(0xD0)，引入 dumb buffer 的引用式退役生命周期（park/retire、扫描标记、`commit_lock` 串行化），带 `abi-tests/drm-gem-close` 回归包。
- **!1580** — ext4/JBD2 的日志批量缓冲分配失败时回退到逐块写入，保留错误传播和刷盘顺序。 [Jenkins #5590](https://jenkins.openkylin.top/job/x-kernel-ci-test/5590/)
- **!1581** — 扩大 ARM64 ELF 映像可用的装载区间，兼容高地址的 `PT_LOAD` 段。 [Jenkins #5591](https://jenkins.openkylin.top/job/x-kernel-ci-test/5591/)
- **!1582** — 在进程和线程的 `status` 中补充 `Groups`，支持用户命名空间映射和长列表分段读取。 [Jenkins #5596](https://jenkins.openkylin.top/job/x-kernel-ci-test/5596/)
- **!1583** — 在 `PageMeta` 上记录用户页帧映射，覆盖 fork、COW、大页、线性和共享映射解除。 [Jenkins #5599](https://jenkins.openkylin.top/job/x-kernel-ci-test/5599/)
- **!1584** — VirtIO GPU 的 `GET_CAPS` 支持大于设备回包的用户缓冲，只复制有效的能力数据。 [Jenkins #5600](https://jenkins.openkylin.top/job/x-kernel-ci-test/5600/)
- **!1585** — 未连接的 TCP socket 开启 `SO_KEEPALIVE` 后仍可设置 `TCP_KEEPIDLE`，保留已连接 socket 的原有定时行为。 [Jenkins #5601](https://jenkins.openkylin.top/job/x-kernel-ci-test/5601/)
- **!1586** — 将本地 DRM dumb 扫描输出缓冲上限提高到 32 MiB，覆盖 2K 和 4K，并保留 blob 和外部导入的大小限制。 [Jenkins #5602](https://jenkins.openkylin.top/job/x-kernel-ci-test/5602/)
- **!1587** — 为 `status` 和 `stat` 提供驻留内存读数，并保留对 `PROT_NONE` 驻留页的统计。
- **!1588** — 实现 `process_vm_readv`，等待可重试的读缺页，并在重试时重新检查访问权限。
- **!1589** — 提供只读 `/proc/<pid>/mem`，在打开时检查附加权限，目标退出或替换地址空间后旧描述符返回 EOF。
- **!1595** — 基于 !1583 的页帧映射数提供 `smaps_rollup` 中的 RSS 和 PSS。用户态对照记录了 `PROT_NONE` 下的记账差异。 [回归用例](https://gitee.com/openkylin/starry-test-harness/pulls/301)
