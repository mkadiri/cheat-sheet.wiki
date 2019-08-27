```
# install golang on ubuntu
sudo apt-get update && sudo apt-get install golang-go

# clone golang project
https://github.com/mkadiri/golang-microservice
```

```
# test multiple packages
go test ./...

# build go application, make it verbose and specify output
go build -v -o /bin/app

# running binary
sudo chmod +x [binary]
./[binary]
```

### robot go
```
# install - https://github.com/go-vgo/robotgo

sudo apt-get install gcc libc6-dev && \
sudo apt-get install libx11-dev xorg-dev libxtst-dev libpng++-dev && \
sudo apt-get install xcb libxcb-xkb-dev x11-xkb-utils libx11-xcb-dev libxkbcommon-x11-dev && \
sudo apt-get install libxkbcommon-dev && \
sudo apt-get install xsel xclip && \
go get github.com/go-vgo/robotgo
```

### building and running binary
```
# linux
env GOOS=linux GOARCH=amd64 go build -o app && \
chmod +x app && \
./app

# mac os
env GOOS=darwin GOARCH=amd64 go build -o app && \
chmod +x app && \
./app
```