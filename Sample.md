```
docker run --rm -it ubuntu:18.04

apt-get -qq update
apt-get install -y sudo curl

# Setup non-root user
useradd -ms /bin/bash dev
echo "dev ALL=(ALL:ALL) NOPASSWD: ALL" | tee -a /etc/sudoers
su dev

# Setup RVM & Ruby
sudo apt install -yy gpg
gpg --keyserver keyserver.ubuntu.com --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
curl -sSL https://get.rvm.io | bash -s -- --version 1.29.12
source ~/.rvm/scripts/rvm
rvm install 2.7.5
rvm use 2.7.5 --default

gem update --no-document --system 3.3.9
gem install bundler -v=2.3.9

mkdir ~/bundle_example
cd ~/bundle_example

cat >Gemfile <<EOL
source 'https://rubygems.org'
gem 'barcode', '0.2'
EOL

# This works
gem install barcode -v=0.2 --no-document

# Reset
gem uninstall barcode -ax
``
