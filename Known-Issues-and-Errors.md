# Possible Errors

**Error: Docker permission**

`docker: Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Post http://%2Fvar%2Frun%2Fdocker.sock/v1.40/containers/create?name=gaming-ubuntu_pymarl_GPU_all_sZjD: dial unix /var/run/docker.sock: connect: permission denied.`
`See 'docker run --help'.`

**Setup:** 

Run `bash run.sh python3 src/main.py --config=qmix --env-config=sc2 with env_args.map_name=3m save_model=True`

**Solution:** Execute command as `sudo`

**Error: Can not login to asa-cluster.lrz.de**

**Solution:** Flush DNS cache. `sudo systemd-resolve --flush-caches`


***