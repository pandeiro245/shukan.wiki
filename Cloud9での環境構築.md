## インストール
```
docker-compose up -d
sudo yum install -y postgresql-devel
bundle install
bundle exec rails db:create
bundle exec rails db:migrate
npm i -g yarn
yarn install --check-files
```

## 起動
```
bundle exec rails s -b 0.0.0.0
```