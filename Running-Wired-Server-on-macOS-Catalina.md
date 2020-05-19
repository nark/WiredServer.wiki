DEPRECATED (not needed anymore)

On macOS superior to 10.13, if you encounter error related to OpenSSL, you have to manually install it with Homebrew:

1. Consult this [link](https://brew.sh) to learn how to install Homebrew on your Mac
2. Install OpenSSl with the `brew` command:

        brew install openssl@1.0.2

        # or, if the version is no more available:

        brew install https://github.com/tebelorg/Tump/releases/download/v1.0.0/openssl.rb

3. Then install Wired Server, it should work fine.