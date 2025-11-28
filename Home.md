Welcome to the s2r_shai_hulud wiki!


```
mkdir actions-runner && cd actions-runner

curl -o actions-runner-osx-x64-2.329.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.329.0/actions-runner-osx-x64-2.329.0.tar.gzCopied! # Optional: Validate the hash

echo "c5a14e84b358c72ca83bf14518e004a8ad195cc440322fbca2a4fec7649035c7  actions-runner-osx-x64-2.329.0.tar.gz" | shasum -a 256 -c

tar xzf ./actions-runner-osx-x64-2.329.0.tar.gz


./config.sh --url https://github.com/luizavladislavna/s2r_shai_hulud --token ...
```