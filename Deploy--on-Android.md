You can deploy LazyBot in Android using **Termux**. Make sure you have installed Termux from [F-Droid](https://f-droid.org/en/packages/com.termux/).

> _LazyBot uses [Prisma ORM](https://prisma.io) which doesn't work properly in Android ([prisma issue](https://github.com/prisma/prisma/issues/9968)). But we can make it work by using Debian with the help of [PRoot](https://wiki.termux.com/wiki/PRoot)._

## Steps

First update packages in Termux. (_Simply press 'enter' if it asks for input._)

```bash
apt update && apt upgrade -y
```

```bash
termux-setup-storage
```

### Now let's install Debian.

```bash
pkg install proot proot-distro -y && proot-distro install debian
```

Now that PRoot and Debian are installed, you can start Debian using -

```bash
proot-distro login debian
```

### Now let's set up the environment.

```bash
apt update && apt upgrade -y

# Install Required Packages & Tools
apt install git curl openssl build-essential neofetch

# Install NodeJS LTS. (https://github.com/nodesource/distributions#debinstall)
curl -fsSL https://deb.nodesource.com/setup_16.x | bash -
apt-get install -y nodejs

# Enable Yarn Package manager as npm is slow and broken in Android
corepack enable

# Install PM2 Process Manager.
yarn global add pm2
```

### Setup LazyBot ([Available Variables](../wiki/Environmental-Variables))

```bash
# Clone and go to LazyBot directory
git clone https://github.com/XDBots/LazyBot.git
cd LazyBot

# Setup Env file. You can use your preferred Text Editor.
nano .env

# Install node modules
yarn install

# Build LazyBot
yarn build

# Syncronize Database Schema
yarn run db

# Run LazyBot
pm2 start ecosystem.config.js
```


