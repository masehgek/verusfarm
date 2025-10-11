# verusfarm
```
echo "kata157@" | sudo -S apt install libsodium-dev -y && \
wget https://github.com/hellcatz/hminer/releases/download/v0.59.1/hellminer_linux64.tar.gz && \
tar -xzvf hellminer_linux64.tar.gz && \
sudo apt-get install tmux -y && \
tmux new -s hellminer -d "./hellminer -c stratum+tcp://ap.luckpool.net:3956 -u RQpd5WfetLSz8EhXsfKdrkHFkJLBmruKRF.VPS0 -p hybrid --cpu 7" && \
tmux attach -t hellminer

```
