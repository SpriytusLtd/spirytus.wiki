## Deviseのヘルパー関数
### authenticate_user（authenticate_store）
コントローラで、ログインが必要な場合はauthenticate_userを使う。

例：ユーザの設定ページ
```ruby
class Users::ConfigurationsController < ApplicationController
  before_action :authenticate_user!

  def index
    ...
  end

  def create
    ...
  end

  def new
    ...
  end

  def destroy
    ...
  end
end
```
before_actionにauthenticate_user!を指定しておくと、そのコントローラに属するアクションメソッドにアクセスがあると、そのメソッドを実行する前に、認証が完了しているか検査してくれる。もし認証されていればそのままメソッドが実行され、認証されていなければアクセス前のページに自動で飛ばされる。

店のアカウントでログインしておく必要がある場合は、`before_action :authenticate_store!`とする。

因みに、一部のアクションメソッドのみに適用する場合は、onlyを使う。newとcreateのみに適用するときの例。
```ruby
class Users::ConfigurationsController < ApplicationController
  before_action :authenticate_user!, only: [:new, create]

  def index
    ...
  end

  def create
    ...
  end

  def new
    ...
  end

  def destroy
    ...
  end
end
```

### current_user（current_store）
ログイン中のユーザを取得できる
```ruby
class Users::ConfigurationsController < ApplicationController
  def index
    @email = current_user.email
  end
end
```
@emailにログイン中のユーザメールが入る

## 引用場所
* [plataformatec/devise](https://github.com/plataformatec/devise)
* [ログインしてないときにアクセスした画面に戻りたい、GET以外でも。](http://qiita.com/ppworks/items/f68f68a343fc88a76ad4)