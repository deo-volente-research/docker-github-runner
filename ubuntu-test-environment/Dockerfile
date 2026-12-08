FROM getsentry/sentry-cli:latest AS sentry-cli

FROM ubuntu:noble

#Setup OS
RUN apt update -y && apt -y upgrade && apt install lsb-release ca-certificates apt-transport-https software-properties-common wget curl -y

#Add Sentry CLI
COPY --from=sentry-cli /usr/local/bin/sentry /usr/local/bin/sentry
RUN sentry --version

#Install PHP repository
RUN curl -fsSL https://packages.sury.org/php/README.txt -o /tmp/install-php-repository && bash /tmp/install-php-repository

#Fetch latest packages
RUN apt update -y

#Install tzdata
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata

#Install Packages
RUN apt install --no-install-recommends --yes nginx sudo curl git python3-pip rename fonts-roboto-unhinted xvfb mysql-client rabbitmq-server openssh-client mysql-server unzip

#Install php8.5
RUN apt install --no-install-recommends --yes  php8.5-cli php8.5-fpm php8.5-common php8.5-bcmath php8.5-curl php8.5-imagick php8.5-mbstring php8.5-pdo-mysql php8.5-sqlite3 php8.5-zip php8.5-amqp php8.5-gd php8.5-redis php8.5-soap php8.5-xml php8.5-intl php8.5-dom

#Install php8.6
RUN apt install --no-install-recommends --yes  php8.6-cli php8.6-fpm php8.6-common php8.6-bcmath php8.6-curl php8.6-imagick php8.6-mbstring php8.6-pdo-mysql php8.6-sqlite3 php8.6-zip php8.6-amqp php8.6-gd php8.6-redis php8.6-soap php8.6-xml php8.6-intl php8.6-dom

#Install AWSCLI
RUN pip3 install awscli --break-system-packages

#Install composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

#Install NodeJS
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt-get install -y nodejs

#Install Yarn
RUN curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/yarnkey.gpg >/dev/null && echo "deb [signed-by=/usr/share/keyrings/yarnkey.gpg] https://dl.yarnpkg.com/debian stable main" | sudo tee /etc/apt/sources.list.d/yarn.list && sudo apt-get update && sudo apt-get install yarn

#Install Corepack
RUN npm install -g corepack

#Install playwright dependencies
RUN apt install --no-install-recommends --yes xvfb fonts-noto-color-emoji fonts-unifont libfontconfig1 libfreetype6 xfonts-cyrillic xfonts-scalable fonts-liberation fonts-ipafont-gothic fonts-wqy-zenhei fonts-tlwg-loma-otf fonts-freefont-ttf libasound2t64 libatk-bridge2.0-0 libatk1.0-0 libatspi2.0-0 libcairo2 libcups2 libdbus-1-3 libdrm2 libgbm1 libglib2.0-0 libnspr4 libnss3 libpango-1.0-0 libwayland-client0 libx11-6 libxcb1 libxcomposite1 libxdamage1 libxext6 libxfixes3 libxkbcommon0 libxrandr2 ffmpeg libatk1.0-0 libcairo-gobject2 libcairo2 libdbus-1-3 libdbus-glib-1-2 libfontconfig1 libfreetype6 libgdk-pixbuf-2.0-0 libglib2.0-0 libgtk-3-0 libpango-1.0-0 libpangocairo-1.0-0 libx11-6 libx11-xcb1 libxcb-shm0 libxcb1 libxcomposite1 libxcursor1 libxdamage1 libxext6 libxfixes3 libxi6 libxrandr2 libxrender1 libxtst6 libsoup-3.0-0 libenchant-2-2 gstreamer1.0-libav gstreamer1.0-plugins-bad gstreamer1.0-plugins-base gstreamer1.0-plugins-good libicu74 libatk-bridge2.0-0 libatk1.0-0 libcairo2 libdbus-1-3 libdrm2 libegl1 libepoxy0 libevdev2 libffi8 libfontconfig1 libfreetype6 libgbm1 libgdk-pixbuf-2.0-0 libgles2 libglib2.0-0 libglx0 libgstreamer-gl1.0-0 libgstreamer-plugins-base1.0-0 libgstreamer1.0-0 libgtk-3-0 libgudev-1.0-0 libharfbuzz-icu0 libharfbuzz0b libhyphen0 libjpeg-turbo8 liblcms2-2 libmanette-0.2-0 libnotify4 libopengl0 libopenjp2-7 libopus0 libpango-1.0-0 libpng16-16 libproxy1v5 libsecret-1-0 libwayland-client0 libwayland-egl1 libwayland-server0 libwebpdemux2 libwoff1 libx11-6 libxcomposite1 libxdamage1 libxkbcommon0 libxml2 libxslt1.1 libx264-164 libatomic1 libevent-2.1-7

#Install chrome
RUN wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb && apt install --yes ./google-chrome-stable_current_amd64.deb

#Chrome policy for local network acces, required for testcafe
RUN mkdir -p /etc/opt/chrome/policies/managed && echo '{ "LocalNetworkAccessAllowedForUrls": ["*"] }' > /etc/opt/chrome/policies/managed/testcafe.json

#Setup PHP
RUN sed -i 's/memory_limit = 128M/memory_limit = 4096M/g' /etc/php/8.5/cli/php.ini
RUN sed -i 's/memory_limit = 128M/memory_limit = 4096M/g' /etc/php/8.6/cli/php.ini

# Make cache dir for applications available
RUN mkdir -p /var/www/.cache && chmod 777 /var/www/.cache

#Make php8.5 default
RUN update-alternatives --set php /usr/bin/php8.5

#Disable github dubious owner checks
RUN git config --system --add safe.directory '*'
