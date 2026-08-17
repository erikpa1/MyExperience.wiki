# Linux installation

```
sudo apt-get install -y build-essential pkg-config wget

cd /usr/local/src
sudo wget https://github.com/LibreDWG/libredwg/releases/download/0.13.3/libredwg-0.13.3.tar.gz
sudo tar xf libredwg-0.13.3.tar.gz
cd libredwg-0.13.3

sudo ./configure --disable-bindings --enable-release
sudo make -j$(nproc)
sudo make install
sudo ldconfig
```