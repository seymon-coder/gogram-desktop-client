# GoGram desktop server lock

This fork offers only the bundled GoGram server. The server picker lists one
entry. The Add Server button is hidden, `owpg://addserver` links are ignored,
and custom-server add, edit and remove calls reject changes. Existing local
server selections are ignored when endpoint configuration is restored.

The bundled endpoint is `48.102.206.129:3398` (the current IPv4 address of
`web.lozhka.fun`). Its RSA public key was read from
`https://web.lozhka.fun/owpengram/server-info` when this change was made.
Changing the VPS key or IP requires a new desktop build.

The VPS currently binds MTProto to `127.0.0.1:3398`. The desktop client cannot
connect until that TCP port is reachable from outside the VPS. Set
`TELESRV_LISTEN=0.0.0.0:3398` and `TELESRV_ADVERTISE_IP=48.102.206.129`
in `/opt/gogram/GoGram/run/vps.env`, restart `gogram-next-api.service`,
and allow inbound TCP port 3398 through the host and provider firewalls.
Keep the existing HTTPS route for the web client.

The repository requires its Qt build dependencies and configured `out/` tree
for compilation. This workspace has neither, so the C++ changes were checked
with `git diff --check` only.
