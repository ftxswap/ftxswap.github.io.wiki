# 1. Install yarn

    sudo apt install curl
    curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
    echo "deb https://dl.yarnpkg.com/debian/ stable main" |
    sudo tee /etc/apt/sources.list.d/yarn.list
    sudo apt update && sudo apt install yarn

# 2. Clone github repo

    cd
    git clone https://github.com/ftxswap/ftxswap.github.io.git ftxswap
    cd ftxswap
    git checkout v2

# 3. Install yarn dependencies
    yarn

# 4. Run uniswap for development purposes
    yarn start

> You should see uniswap launch in your browser on localhost:3000. Customize settings by editing the package.json file.

# 5. Production Deployment
    yarn run build
    yarn serve build

# 6. Optional environment configurations

You can use your own Infura API key by editing the .env.local file. Change REACT_APP_NETWORK_ID to "{yourNetworkId}", and change REACT_APP_NETWORK_URL to e.g. "https://{yourNetwork}.infura.io/v3/{yourKey}".

    cp .env .env.local





