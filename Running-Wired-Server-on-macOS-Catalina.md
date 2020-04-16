You have to manually install OpenSSL with Homebrew prior to install Wired Server on macOS 10.15 Catalina.

1. Consult this [link](https://brew.sh) to learn how to install Homebrew on your Mac
2. Install OpenSSl with the `brew` command:

        brew install openssl@1.0.2

        # or, if the version is not more available:

        brew install https://github.com/tebelorg/Tump/releases/download/v1.0.0/openssl.rb

3. Then install Wired Server, it should work fine.