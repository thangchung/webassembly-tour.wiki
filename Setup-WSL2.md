```
# access to wasl drives from windows explorer
\\wsl$
```

```bash
# install build stuffs on WSL2 (Ubuntu)
sudo apt install build-essential
```

```bash
cmd /c "set KUBECONFIG=C:\Users\thangchung\.krustlet\config\kubeconfig && krustlet-wasi --port 3000 --bootstrap-file C:\Users\thangchung\.krustlet\config\bootstrap.conf"
```

```bash
krustlet-wasi --port 3000 --bootstrap-file C:\Users\thangchung\.krustlet\config\bootstrap.conf
```

