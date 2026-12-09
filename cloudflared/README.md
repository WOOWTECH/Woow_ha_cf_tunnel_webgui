# Woow Cloudflared

用 Cloudflare Tunnel 從外部連回 Home Assistant，不必在路由器開任何連接埠。
附網頁管理介面（側邊欄的 Cloudflared，經 Home Assistant 登入保護）：看通道
狀態、首次設定精靈直接給出 Cloudflare 授權連結、編輯設定、看日誌。

- 需要一個 DNS 由 Cloudflare 管理的網域（例如 example.com）。
- 可用本機管理的通道（外掛建立），或在 Cloudflare 後台建立通道後貼上 Tunnel Token。
- 安裝後的完整說明請看「說明文件」分頁。

Use a Cloudflare Tunnel to reach Home Assistant from outside without opening any
ports, with a web GUI in the sidebar for tunnel status, first-time setup, settings
and logs.

Fork of [homeassistant-apps/app-cloudflared][upstream]; the tunnel core and its
options are unchanged.

[upstream]: https://github.com/homeassistant-apps/app-cloudflared
