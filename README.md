# muse-vm-rebirth

Muse.ai 托管 VM 全套环境一键重建脚本（幂等）。

## 用法（VM 回收/重置后，把这一行贴给 Muse 聊天层或 Hermes）：

```bash
curl -fsSL https://raw.githubusercontent.com/<OWNER>/muse-vm-rebirth/main/rebirth-vm-rebuild.sh | bash
```

## 重建内容（7 步幂等）
1. Hermes Agent 安装（git 方式，已装跳过）
2. hermes-purge 补丁（C41-C55 代码层，--target=/home/hatch/hermes）
3. Magpie 网关 3425 + kilo-free-all 免费模型
4. hermes serve 9119 + gateway run（TG bot 回连）
5. SOUL 双档：/home/hatch/SOUL.md（1073B operator 档，bind mount）+ hermes-home/SOUL.md（2727B + FILE-AUTHORITY）
6. systemd soul-guard.timer（60s 自愈守卫）
7. 自动验收（端口 + 字节数 + timer 状态输出）

## 版本
- v2 2026-12-13：初始公开
