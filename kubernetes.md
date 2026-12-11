# Using Kubernetes MCP Server with Claude Code CLI

* https://github.com/containers/kubernetes-mcp-server/blob/main/docs/getting-started-claude-code.md

```bash
$ ll /Users/huzhi/work/code/py_code/taichuai/taichu-studio/ai-dx.yaml
-rw-r--r-- 1 huzhi huzhi 355 Nov 16 17:07 /Users/huzhi/work/code/py_code/taichuai/taichu-studio/ai-dx.yaml

$ kubectl --kubeconfig='/Users/huzhi/work/code/py_code/taichuai/taichu-studio/ai-dx.yaml' get nodes
NAME           STATUS   ROLES                             AGE     VERSION
10.122.1.10    Ready    worker                            528d    v1.32.6
10.122.1.114   Ready    worker                            27d     v1.32.6
10.122.1.5     Ready    worker                            275d    v1.32.6
172.16.10.51   Ready    worker                            331d    v1.32.6
172.16.10.55   Ready    controlplane,etcd,master,worker   3y21d   v1.32.6

$ cat > "$HOME/.config/kubernetes-mcp-server.toml" <<'EOF'
read_only = true
EOF

$ cat ${HOME}/.config/kubernetes-mcp-server.toml
read_only = true

$ mkdir -p ${HOME}/.kube

$ touch ${HOME}/.kube/mcp-viewer.kubeconfig

$ cat /Users/huzhi/work/code/py_code/taichuai/taichu-studio/ai-dx.yaml > ${HOME}/.kube/mcp-viewer.kubeconfig

$ kubectl --kubeconfig=${HOME}/.kube/mcp-viewer.kubeconfig get nodes
NAME           STATUS   ROLES                             AGE     VERSION
10.122.1.10    Ready    worker                            528d    v1.32.6
10.122.1.114   Ready    worker                            27d     v1.32.6
10.122.1.5     Ready    worker                            275d    v1.32.6
172.16.10.51   Ready    worker                            331d    v1.32.6
172.16.10.55   Ready    controlplane,etcd,master,worker   3y21d   v1.32.6

$ claude mcp add-json kubernetes-mcp-server \
  '{"command":"npx","args":["-y","kubernetes-mcp-server@latest","--config","'"${HOME}"'/.config/kubernetes-mcp-server.toml"],"env":{"KUBECONFIG":"'${HOME}'/.kube/mcp-viewer.kubeconfig"}}' \
  -s user
✔ Added stdio MCP server kubernetes-mcp-server to user config

$ claude mcp list
kubernetes-mcp-server: npx -y kubernetes-mcp-server@latest --config /home/huzhi.guest/.config/kubernetes-mcp-server.toml - ✔ Connected

```
