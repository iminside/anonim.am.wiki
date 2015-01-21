## Создание приложения с помощью Nali

**Nali** - это фреймворк для разработки асинхронных веб приложений, включающий в себя веб-сервер и инструменты для создания как клиентской, так и серверной части. Серверная часть разрабатывается на языке **Ruby**, клиентская часть на **Coffeescript** (или Javascript), **Sass** (или scss, css) и **Html** (или erb)

### Постановка задач

Необходимо создать небольшой анонимный чат, без регистрации, со следующими возможностями:

* поиск собеседника по полу
* ведение сразу нескольких диалогов
* смайлы в чате
* звуковое уведомление о новом сообщении
* смена звука уведомления
* личная фотогаллерея у каждого пользователя
* загрузка нескольких фотографий одновременно путем выбора или перетаскивания
* ник и личный образ (иконка) у каждого пользователя 
* создание аватара из фотографии
* отправка фотографий в диалог
* создание ссылки автологина, для последующего входа в аккаунт и продолжения переписки
* добавление ссылки автологина в закладки или отправка на e-mail
* смена цветовой гаммы оформления 


### Генерация каркаса приложения

* Устанавливаем Nali с помощью командной строки:

	***gem install nali***

* Создаем новое приложение

	***nali new chat***

* Переходим в директорию приложения:

	***cd chat***
  
* Устанавливаем зависимости:

	***bundle install***

* Запускаем веб-сервер:

	***bundle exec thin start***

* Открываем браузер и переходим по адресу `http://localhost:3000`
  
 	Видим первую подготовленную страницу **"Welcome to Nali"**

### Подключим jQuery

В качестве библиотеки для работы  с DOM, Nali из коробки использует [jBone](https://github.com/kupriyanenko/jbone), но при необходимости её легко можно заменить любой другой библиотекой с jQuery-подобным синтаксисом. В нашем приложении мы будем использовать несколько jQuery плагинов, поэтому нам потребуется и сам jQuery, скачаем сжатую версию и расположим её по адресу `vendor/client/javascripts/jquery.min.js`, после чего подключим её. Открываем `app/client/javascripts/application.js.coffee`

```coffeescript
#= require nali
#= require_tree .

Nali.Application.run()
```
и вносим необходимые правки
```coffeescript
#= require jquery.min
#= require nali
#= require_tree .

Nali.Application.run
  domEngine: jQuery
  # определим запуск приложения с библиотекой jQuery
  title:     'Сервис анонимного общения'
  # заодно установим заголовок по умолчанию
```
инструкция `#= require jquery.min` говорит, что надо подключить файл `jquery.min.js`, а ruby gem `sprockets`, работающий в качестве файлопровода, автоматически найдет его, по умолчанию js-файлы ищутся в:

* app/client/javascripts
* lib/client/javascripts
* vendor/client/javascripts

### Подключим gem compass

Открываем Gemfile
```ruby
source 'https://rubygems.org'

gem 'nali'

# Use sqlite3 as the database for Active Record
gem 'sqlite3'

# Use Uglifier as compressor for JavaScript client
gem 'uglifier'

# Use debugger
#gem 'debugger'
```
и дописываем в него строку подключения compass
```ruby
source 'https://rubygems.org'

gem 'nali'

gem 'compass'

# Use sqlite3 as the database for Active Record
gem 'sqlite3'

# Use Uglifier as compressor for JavaScript client
gem 'uglifier'

# Use debugger
#gem 'debugger'
```
производим установку, с помощью команды терминала
```
bundle install
```
сразу же подключим его css reset, открываем `app/client/stylesheets/application.sass`
```sass
/*
 *= require_self
 *= require_tree .
 */
```
добавляем
```sass
/*
 *= require_self
 *= require_tree .
 */

@import compass/reset
```

### Создадим файл основных цветов

Т.к. нам необходимо сделать для пользователя возможность смены цветовой гаммы оформления сайта, возьмем следующую палитру
![](./wiki/images/colors.png)
и создадим на её основе файл основных цветов, положим его в `app/client/stylesheets/colors.css.sass`
```sass
$white-light:  #ECF0F1
$white-dark:   #BDC3C7

$grey-light:   #96A6A6
$grey-dark:    #808B8D

$black-light:  #34495E
$black-dark:   #2D3E50

$red-light:    #E74C3C
$red-dark:     #C0392B

$orange-light: #E67E22
$orange-dark:  #D35400

$yellow-light: #F1C40F
$yellow-dark:  #F39C12

$green-light:  #2ECC71
$green-dark:   #27AE60

$azure-light:  #1ABC9C
$azure-dark:   #16A085

$blue-light:   #3498DB
$blue-dark:    #2980B9

$violet-light: #AF7AC4
$violet-dark:  #8E44AD
```
Теперь этот файл можно подключить в любой другой просто добавив в начале

	@import colors

Всего в оформлении будем использовать 10 цветов (по два оттенка каждого), первые три (белый, серый, черный) будут общими во всех гаммах оформления, остальные семь - как раз каждый для своей темы оформления.

### Создадим и подключим шрифты

Начитавшись статей про иконческие шрифты, я решил заюзать их в этом проекте "по максимуму" и через различные онлайн сервисы создал их аж 3 штуки: `interface` - в этом собраны иконки оформления интерфейса приложения, `emoticons` - тут смайлики для чата, `faceicons` - тут набор личных образов для пользователей, ну и для оформления заголовков приложения будем использовать `GardenC  Regular`. Все шрифты были сложены в `public/fonts`, а их стили прописались в `app/client/stylesheets/fonts`, теперь они автоматически подключаются в наш проект.

### Редактируем главную страницу

На главной странице будем предлагать пользователю выбрать желаемый цвет оформления и свой пол.
Открываем файл `app/client/templates/home/index.html` (он автоматически был создан при генерации приложения) и заменяем его html-код следующим
```html
<div class="HomeIndex { @color }">
  <div class="logo">
    <div>anonim.am</div>
    <div>сервис анонимного общения</div>
  </div>
  <div class="colors">
    <% %w(red orange yellow green azure blue violet).each do |color| %>
    <a class="<%= color %>" href="@@update/color:<%= color %>"></a>
    <% end %>
  </div>
  <div class="gender_buttons">
    <div>Кто Вы? Парень или девушка?</div>
    <a href="@@update/gender:man">
      <span><i class="faceicon-man0"></i></span>
      <span>я парень</span>
    </a>
    <a href="@@update/gender:woman">
      <span><i class="faceicon-woman0"></i></span>
      <span>я девушка</span>
    </a>
  </div>
</div>
```
шаблоны в `Nali` имеют возможность предварительной компиляции на сервере, в данном случае для генерации семи ссылкок выбора цвета оформления мы использовали конструкции `<% %>` ruby шаблонизатора `erb`, поэтому чтобы они обработались перед отдачей на клиент необходимо исправить расширение шаблона с `index.html` на `index.html.erb`, в итоге клиенту будет отдан шаблон следующего вида
```html
<div class="HomeIndex { @color }">
  <div class="logo">
    <div>anonim.am</div>
    <div>сервис анонимного общения</div>
  </div>
  <div class="colors">
    <a class="red" href="@@update/color:red"></a>
    <a class="orange" href="@@update/color:orange"></a>
    <a class="yellow" href="@@update/color:yellow"></a>
    <a class="green" href="@@update/color:green"></a>
    <a class="azure" href="@@update/color:azure"></a>
    <a class="blue" href="@@update/color:blue"></a>
    <a class="violet" href="@@update/color:violet"></a>
  </div>
  <div class="gender_buttons">
    <div>Кто Вы? Парень или девушка?</div>
    <a href="@@update/gender:man">
      <span><i class="faceicon-man0"></i></span>
      <span>я парень</span>
    </a>
    <a href="@@update/gender:woman">
      <span><i class="faceicon-woman0"></i></span>
      <span>я девушка</span>
    </a>
  </div>
</div>
```
Для оформления нашего шаблона добавляем стили в файл `app/client/stylesheets/home/index.css.sass` (он также был создан при генерации приложения), Nali по умолчанию использует препроцессор `sass`, для использования `scss` нужно просто переименовать расширение файла на `index.css.scss` или вовсе на `index.css` для использования чистого `css`. 

#### Настроим вид
После генерации `app/client/javascripts/views/home/index.js.coffee` выглядит так:
```coffeescript
Nali.View.extend HomeIndex:

  events:  []

  helpers: {}
  
  onDraw:  ->

  onShow:  ->

  onHide:  ->
```
нам необходимо добавить немного анимации при показе его представления, а также сменить заголовок приложения, для этого нам нужен колбек `onShow`:
```coffeescript
Nali.View.extend HomeIndex:

  onShow: ->
    @Application.setTitle 'Сервис анонимного общения'
    # установим заголовок
    colors = @element.find( '.colors' ).addClass( 'show' )
    # покажем цветные ссылки с помощью css-анимации
    setTimeout =>
      colors.addClass( 'shown' ).removeClass 'show'
      # через одну секунду сменим текст под логотипом
      ( text = @element.find( '.logo div:nth-child(2)' ) ).animate opacity: 0, 300, =>
        text.text 'Какой цвет Вам нравится?'
        text.animate opacity: 1, 300
    , 1000
```

#### Как это будет работать
Изначально, при отображении представления кнопки выбора пола не видны. При нажатии на одну из семи цветных ссылок, например на красную, модель `Home`, которой принадлежит вид, выполнит команду `update(color: 'red')` и изменит (а точнее установит, т.к. его еще нет) свойство `color='red'`. На эти изменения отреагирует вид и атрибут `class` тега
```html
<div class="HomeIndex { @color }">
```
изменится с такого (свойства `color` в модели еще нет, поэтому ничего не вставляется на месте инструкции)
```html
<div class="HomeIndex ">
```
на такой
```html
<div class="HomeIndex red">
```
что приведет к показу кнопок выбора пола красного цвета. Нажатие на такую кнопку, например на "я парень", приведет к тому, что модель выполнит `update(gender: 'man')` и установит у себя свойство `gender='man'`, после чего вызовет внутренний колбек `onUpdateGender`, где мы можем разместить код создающий пользователя, т.к. все данные для этого у нас есть - цвет и пол. Отредактируем `app/client/javascripts/models/home.js.coffee`:
```coffeescript
Nali.Model.extend Home:

  onUpdateGender: ->
    if @color? and @gender?
      @query 'users.create', gender: @gender, color: @color,
      # отправим запрос в экшен create контроллера UsersController 
      # с параметрами { gender: 'man', color: 'red' }
        ( token ) =>
          # в случае успеха, контроллер должен запустить success-callback
          # передав в него токен созданного пользователя
          @redirect 'user/auth/' + token
          # переадресуем роутер на экшен auth контроллера Users
          # передав ему полученный токен
        =>
          # при неудаче просто обновим страницу
          @redirect 'home'
``` 

### Регистрация и аутентификация
**Регистрация** нового пользователя будет заключаться в создании и сохранении модели User с выбранным цветом и полом, дополнительно у новой модели будет генерироваться персональный токен, который после входа будет сохраняться в cookie.
**Аутентификация** будет основываться на предоставлении пользователем токена для поиска соответствующего ему юзера.
#### Создаем модель пользователя
Выполняем в терминале команду 

	$ nali model User

и получаем следующие файлы

* `app/client/javascripts/models/user.js.coffee` - *клиентская модель*
* `app/client/javascripts/controllers/users.js.coffee` - *клиентский контроллер*
* `app/server/models/user.rb` - *серверная модель*
* `app/server/controllers/users_controller.rb` - *серверный контроллер*

Создаем миграцию для создания таблицы `users`

	$ bundle exec rake db:create_migration NAME=create_users

мы получим файл `db/migrate/20141121081117_create_users.rb`, открываем его
``` ruby
class CreateUsers < ActiveRecord::Migration
  def change
  end
end
```
и дополняем его командой создания таблицы с нужными нам полями, обязательно добавляем `t.timestamps` для правильной работы синхронизации модели между клиентом и сервером
```ruby
class CreateUsers < ActiveRecord::Migration
  def change
    create_table :users do |t|
      t.string  :token,  limit: 32                 # токен
      t.string  :name,   limit: 100                # имя
      t.string  :gender, limit: 5                  # пол
      t.string  :color,  limit: 10                 # цвет
      t.integer :image,  default: 0                # образ
      t.integer :search, default: 1, limit: 1      # вкл/выкл поиск
      t.boolean :online, default: false            # онлайн??
      t.string  :who,    default: 'all', limit: 10 # кого искать
      t.integer :how,    default: 1, limit: 1      # скольких искать
      t.integer :sound,  default: 1, limit: 2      # звук уведомления
      t.string  :avatar, limit: 32                 # аватарка
      
      t.timestamps # поля created_at и updated_at

      t.index :token, unique: true
    end
  end
end
```
Мигрируем

	$ bundle exec rake db:migrate

#### Настраиваем серверную модель
добавляем

* валидации
* автогенерацию токена при создании нового юзера
* автогенерацию имени по умолчанию при создании нового юзера
* настраиваем уровень доступа `owner` в методе `access_level`

в итоге модель приобретает такой вид
```ruby
# encoding: utf-8
class User < ActiveRecord::Base

  include Nali::Model

  validates :name,   length: { in: 3..30 }
  validates :gender, inclusion: { in: %w(man woman) }
  validates :color,  inclusion: { in: %w(red orange yellow green azure blue violet) }
  validates :token,  length: { is: 32 }
  validates :search, inclusion: { in: 0..3 }
  validates :who,    inclusion: { in: %w(man woman all) }
  validates :how,    inclusion: { in: 1..3 }

  after_initialize do
    self.token ||= generate_token
    self.name  ||= self.gender == 'man' ? 'Аноним' : 'Анонимка'
  end

  def access_level( client )
    return :owner if client[ :user ] and client[ :user ] == self
    :unknown
  end
  
  private
  
    def generate_token
      begin
        token = SecureRandom.hex 16
      end while User.exists?( token: token )
      token
    end
    
end
```
Открываем файл `app/server/models/access.yml` и в секции `read` модели юзер для уровня `owner` прописываем доступные для чтения свойства модели, т.к. это владелец разрешаем ему читать всё
```yaml
User:
  create:
  read:
    owner:   [ name, gender, color, image, online, avatar, search, who, how, sound ]
  update:
  destroy:
```
#### Настраиваем клиентскую модель
Изначально она выглядит у нас так:
```coffeescript
Nali.Model.extend User:

  attributes: {}
```
описываем её атрибуты, их валидации и модель принимает такой вид
```coffeescript
Nali.Model.extend User:

  attributes:
    name: # ник
      length:    in: [ 3..30 ]
      notice:    warning:  'Длина имени должна быть от 3 до 30 символов'
    color: # цвет интерфейса
      presence:  true
      inclusion: [ 'red', 'orange', 'yellow', 'green', 'azure', 'blue', 'violet' ]
    gender: # пол
      presence:  true
      inclusion: [ 'man', 'woman' ]
    image:  # иконка-образ
      default:   0
      format:    'number'
    search: # вкл/выкл поиск
      default:   0
      inclusion: [ 0..3 ]
      format:    'number'
    online: # онлайн или нет
      default:   false
      format:    'boolean'
    who: # кого искать
      default:   'all'
      inclusion: [ 'man', 'woman', 'all' ]
    how: # скольких искать
      default:   1
      inclusion: [ 1..3 ]
      format:    'number'
    sound: # звук уведомления
      default:   0
      inclusion: [ 0..25 ]
      format:    'number'
    avatar:      null # аватар
```
#### Настраиваем серверный контроллер
Для создания нового юзера добавим в контроллер метод `create`, для аутентификации добавим метод `auth`, в итоге наш контроллер приобретает следующий вид
```ruby
class UsersController < ApplicationController
  
  include Nali::Controller
  
  def create
    user = User.new gender: params[ :gender ], color: params[ :color ]
    # создаем новую модель и пытаемся её сохранить
    if user.save
      # если сохранение прошло успешно, вызываем на клиенте 
      # success-callback передав ему токен нового юзера
      trigger_success user.token
    else
      # иначе вызываем failure-callback
      trigger_failure
    end
  end
  
  def auth
    if !client[ :user ] and @user = User.find_by_token( params[ :token ] )
      # если клиент не аутентифицирован и  
      # существует юзер с полученным токеном
      @user.update online: true
      # изменяем у него свойство online в true
      client[ :user ] = @user
      # заносим модель в хранилище клиента
      @user.sync client
      # синхронизируем её со всем клиентами, следящими за ней,
      # включая текущего
      trigger_success @user.id
      # вызываем на текущем клиенте success-callback 
      # передав ему id пользователя
      client.other_tabs { |tab| tab.app_run( :auth, @user.token ) unless tab[ :user ] }
      # если у пользователя есть еще открытые вкладки с чатом
      # вызываем на них метод auth объекта Nali.Application,
      # передав ему токен юзера, т.е. заставляем аутентифицироваться
    else
      trigger_failure
      # иначе вызываем failure-callback
    end
  end
  
end
```
В данном коде `client.other_tabs` - это метод, который возвращает все клиенты, кроме текущего, являющиеся вкладками одного браузера, также существует метод `all_tabs`, который действует аналогично с той лишь разницей, что не исключает текущего клиента из списка. Оба метода могут применять блок кода к каждому клиенту списка.

Метод `app_run` позволяет с сервера вызывать методы клиентского объекта `Nali.Application`, передавая ему параметры.

#### Настраиваем клиентский контроллер
Изначально он не имеет экшенов и выглядит так
```coffeescript
Nali.Controller.extend Users:

  actions: {}
```
Модель `Home` после создания нового пользователя будет перенапрявлять роутер по адресу `user/auth/[token]`, для его обработки нужно создать в контроллере соответствующий экшен:
```coffeescript
Nali.Controller.extend Users:

  actions: 

    default: 'index'

    index: ->
      @collection.freeze().add @Application.user
      # экшен index, соответствует адресу /user/index
      # а также /user т.к. является экшеном по умолчанию

    'auth/:token': ->
      # экшен auth принимающий параметр token
      if not @Application.user? and @params.token?
        # если не аутентифицированы  и параметр token существует
        @Application.auth @params.token, 'user'
        # запускаем аутентификацию с последующим переходом
        # на страницу /user
        @stop()
        # и останавливаем работу контроллера
      else @redirect 'home'
      # иначе возвращаем роутер на страницу /home
```
в экшене index коллекция моделей пуста, т.к. нет ни одного фильтра для их отбора, поэтому мы замораживаем её и принудительно добавляем в неё модель нашего пользователя из свойства `@Application.user`. Можно конечно обойтись без этого и добавить фильтр для отбора моделей в экшен
```coffeescript
  actions:
    'index/id': ->
    # тогда коллекция будет содержать модель с соответствующим id
```
но в таком случае ссылка для перехода в экшен должна будет выглядеть так `/user/index/25` (где 25 это `id` юзера) вместо `/user/index` или `/user/25` вместо `/user`, а если можно короче, то зачем делать длиннее?

#### Настраиваем аутентификацию
В объекте `Nali.Application` разместим метод `auth`, проводящий аутентификацию, и переопределим метод `onConnectionOpen`, сделав так, чтобы при обновлении страницы, защищенной аутентификацией, она (аутентификация) производилась до запуска роутера.
```coffeescript
Nali.Application.expand(
  # переопределяем стандартный метод
  onConnectionOpen: ->
    if token = @Cookie.get 'token' then @auth token
    # если в куках есть токен, запускаем аутентификацию
    else @redirect()
    # иначе выполняем стандартное действие - переход
    # на адрес из адресной строки браузера

  # добавляем новый метод 
  auth: ( token, url ) ->
    # метод используется в двух местах - в экшене auth
    # контроллера Users и в текущем объекте после открытия
    # соединения с сервером
    @query 'users.auth', token: token,
    # отправляем на сервер запрос в экшен auth контроллера 
    # UsersController, передав ему токен
      ( id ) =>
        # назначаем success-callback
        @user = @Model.User.find id
        # находим модель пользователя в локальной таблице
        # и сохраняем её в свойстве user текущего объекта 
        # теперь она везде доступна как @Application.user
        @Cookie.set 'token', token, live: 5000
        # устанавливаем либо обновляем token в куках
        @redirect url
        # переходим на нужный адрес, если url не определено
        # переход произойдет на адрес из адресной строки
      =>
        # назначаем failure-callback, т.е. при неудаче
        @redirect url
        # просто переходим на нужный адрес или адрес из адресной 
        # строки, а там пускай контроллер разбирается
).run
  domEngine: jQuery
  title:     'Сервис анонимного общения'
```
Теперь будем считать, что клиент аутентифицирован, если в объекте `Nali.Applciation` существует свойство `user`. 
Добавим в экшен `index` контроллера `Homes` редирект на страницу `/user`, если клиент аутентифицирован
```coffeescript
index: ->
  @redirect 'user' if @Application.user?
  @collection.freeze().add @Model.Home.new()
```
а в экшен `index` контроллера `Users` наоборот редирект на страницу `/home`, если клиент не аутентифицирован
```coffeescript
index: ->
  @redirect 'home' unless @Application.user?
  @collection.freeze().add @Application.user
```
На сервере же признаком того, что клиент аутентифицирован будет наличие в его хранилище модели `User`.

### Оформляем интерфейс пользователя

Если сейчас запустить сервер `$ bundle exec thin start`, открыть главную страницу `http://localhost:3000`, выбрать цвет и пол, то визуально ничего не произойдет, ответ на вопрос "почему?" нам даст консоль браузера, в которой мы увидим ошибку `View "index" of model "User" does not exist`. Что происходит? Вот что:

* модель `Home` отправляет на сервер запрос на создание юзера, назначая обработчики `success` (успеха) и `failure` (неудачи)
* сервер создает и сохраняет модель юзера, после чего вызывает `success-callback`, передавая ему токен нового юзера
* колбек делает переадресацию на адрес `/user/auth/[token]` (экшен `auth` контроллера `Users`) для проведения аутентификации
* как только клиент аутентифицировался происходит переход на адрес `/user`, т.е. в экшен `index` контроллера `Users`, где в пустую коллекцию добавляется единственная модель из свойства `@Application.user`
* контроллер `Users` после выполнения экшена дает команду моделям коллекции на показ вида `index` и тут происходит ошибка - такого вида не существует

#### Добавляем вид UserIndex

Выполняем в терминале команду

	$ nali view UserIndex

Получаем файлы

* `app/client/javascripts/views/user/index.js.coffee` - *сам вид*
* `app/client/stylesheets/user/index.css.sass` - *его стили*
* `app/client/templates/user/index.html` - *шаблон*

Запускаем сервер, обновляем страницу - ошибка пропала, все работает - в тег `body` вставляется `<div class="UserIndex"></div>` - представление вида `UserIndex`.
Если подумать, над внешним видом интерфейса, то не трудно прийти к выводу о том, что ко многим элементам управления необходимо иметь доступ со всех внутренних страниц приложения, точнее говоря - тулбар сверху и список контактов слева должны быть видны всегда. Поэтому для внутренних страниц создадим макет (layout) с этими элементами управления.

#### Добавляем вид UserInterface
Этот вид будет макетом внутренних страниц, используем генератор

	$ nali view UserInterface

Открываем шаблон `app/client/templates/user/interface.html` и добавляем не него следующий html-код
```html
<div class="UserInterface { @color }">
  <!-- инструкция { @color } будет определять цветовую гамму -->
    <div class="toolbar">
      <div class="tools">
        <!--кнопка показать диалоги (будет видна на малых экранах)-->
        <a class="button dialogs" href="@@toggleDialogs">
          <i class="interface-chat"></i>
        </a>
        <!--блок с заголовком приложения-->
        <span class="title">{ @Application.title }</span>
        <!--кнопка на страницу user/index-->
        <a class="button face" href="/user">
          <i class="faceicon-{ @gender }{ @image }"></i>
        </a>
        <!--кнопка открытия фотогаллереи-->
        <a class="button photos" href="@@showPhotos">
          <i class="interface-photos"></i>
        </a>
        <!--кнопка смены цветовой гаммы-->
        <a class="button colors" href="@@showColor">
          <i class="interface-colors"></i>
        </a>
        <!--кнопка на страницу настроек поиска user/search-->
        <a class="button settings" href="/user/search">
          <i class="interface-settings"></i>
        </a>
        <!--кнопка включения/выключения поиска-->
        <a class="button" href="@@toggleSearch">
          <i class="interface-search"></i>
        </a>
      </div>
    </div>

    <div class="contacts">
      Список контактов
    </div>

    <div class="content">
      { yield }
    </div>

</div>
```
Инструкция `{ yield }` определяет место вставки контента. Добавим стили в файл `app/client/stylesheets/user/interface.css.sass`.

#### Настраиваем вид UserIndex
 Стили вида описываются в файле `app/client/stylesheets/user/index.css.sass`. Для того, чтобы вид отобразился в макете, необходимо определить в нем метод `layout`, возвращающий экземпляр вида `UserInterface`
```coffeescript 
Nali.View.extend UserIndex:

  layout: -> @my.viewInterface()

  onShow:  ->
    @_( 'a.face' ).addClass 'button_active'
    # подсвечиваем в тулбаре кнопку этой страницы

  onHide:  ->
    @_( 'a.face' ).removeClass 'button_active'
    # убираем подсветку
```
теперь при переходе на `/user/index` представление вида `UserIndex` отобразится в теге `div.content` макета `UserInterface`, сам макет будет вставлен в тег `body`, в тулбаре будет выделена кнопка с иконкой человечка.

### Делаем настройки поиска

Настройки поиска будут заключаться в паре опций:

* **кого искать** - парня, девушку или без разницы
* **скольких сразу** - одного, двух или трех

#### Добавляем вид UserSearch

	$ nali view UserSearch

Редактируем шаблон `app/client/templates/user/search.html`, для связывания элементов `input:radio` со свойствами модели, мы используем атрибут `bind` в котором указываем имя свойства. Свойство `who` отвечает за то, кого мы ищем, а свойство `how` за то, скольких мы ищем. Особенностью видов Nali является автосохранение на сервере связанных свойств модели при изменении, если элементы форм, к которым они привязаны не обернуты в тег `<form>`. Хелпер `{ =one }` будет менять текстовое содержимое в зависимости от того, кого мы ищем, т.е. если парня, то "одного", если девушку то "одну".
```html
<p>Кого искать</p>
<div class="radio_switch">
  <label><input type="radio" bind="who" value="man" />парней</label>
  <label><input type="radio" bind="who" value="woman" />девушек</label>
  <label><input type="radio" bind="who" value="all" />всех</label>
</div>
<p>Скольких сразу</p>
<div class="radio_switch">
  <label><input type="radio" bind="how" value="1" />{ =one }</label>
  <label><input type="radio" bind="how" value="2" />двух</label>
  <label><input type="radio" bind="how" value="3" />трех</label>
</div>
```
Украшаем  `app/client/stylesheets/user/search.css.sass`.

**Настраиваем сам вид** `app/client/javascripts/views/user/search.js.coffee`
```coffeescript
Nali.View.extend UserSearch:

  layout: -> @my.viewInterface()
  # указываем макет

  helpers:
    one: ->
      if @getMy( 'who' ) is 'woman' then 'одну' else 'одного' 
      # хелпер { =one }

  onShow:  ->
    @Application.setTitle 'Поиск'
    # меняем заголовок приложения
    @activateRadio()
    # вызываем функцию для начальной подсветки выбранных элементов
    @subscribeTo @my, 'update.how', @activateRadio
    @subscribeTo @my, 'update.who', @activateRadio
    # подписываем эту функцию на изменение этих свойств в модели

  activateRadio: ->
    @element.find( '.radio_active' ) .removeClass 'radio_active'
    @element.find( 'input[type=radio]:checked' ).parent().addClass 'radio_active'
    # у radio элементов в стилях свойство display: none, их активность
    # мы будем указывать выделением блока label
    
```

#### Добавляем маршрут к странице поиска
Открываем `Users` контроллер `app/client/javascripts/controllers/users.js.coffee`
```coffeescript
Nali.Controller.extend Users:

  actions: 
  
    default: 'index'
    
    index: ->
      @redirect 'home' unless @Application.user?
      @collection.freeze().add @Application.user
    
    'auth/:token': ->
      if @params.token?
        @Application.auth @params.token, 'user'
        @stop()
      else @redirect 'home'
```
добавляем экшен `search`, настраиваем его как экшен `index`, получаем:
```coffeescript
Nali.Controller.extend Users:

  actions: 
  
    default: 'index'
    
    index: ->
      @redirect 'home' unless @Application.user?
      @collection.freeze().add @Application.user
     
    search: ->
      @redirect 'home' unless @Application.user?
      @collection.freeze().add @Application.user
   
    'auth/:token': ->
      if @params.token?
        @Application.auth @params.token, 'user'
        @stop()
      else @redirect 'home'
```
что-то не то... Содержимое обоих экшенов дублируется. Исправим это спомощью фильтров `before` и `after`
```coffeescript
Nali.Controller.extend Users:

  actions:
    default: 'index'

    before:
      '! auth': ->
        @redirect 'home' unless @Application.user?
        # перед всеми экшенами кроме auth проверяем аутентификацию
    after:
      '! auth': ->
        @collection.freeze().add @Application.user
        # после всех экшенов кроме auth замораживаем коллекцию и 
        # добавляем в нее юзера из @Application.user
    index:   ->

    search:  ->

    'auth/:token': ->
      if @params.token?
        @Application.auth @params.token, 'user'
        @stop()
      else @redirect 'home'
```
Запускаем сервер, смотрим - все вроде работает, вот только при переключениях не сохраняются изменения на сервере, а все потому, что прав у нас на это нет. Исправляем это редактированием секции `update` модели `User` в файле `app/server/models/access.yml` 
```yaml
User:
  create:
  read:
    owner:   [ name, gender, color, image, online, avatar, search, who, how, sound ]
  update:
    owner:   [ who, how ]
  destroy:
```
Отлично, все работает как надо.

Теперь нам нужно сделать настройки личного образа и возможность смены ника пользователя. Хм.. а ведь потом надо будет делать настройки звука и аккаунта. Где ж разместить все эти страницы? Немного подумав, я решил вынести настройки в отдельный раздел, для этого необходимо сделать еще один макет `UserSettings`, в который будут вставляться виды с настройками.

### 

### Выносим настройки в отдельный раздел
Визуально раздел настроек будет выглядеть примерно как окно с вкладками, и вставляться оно будет в макет  `UserInterface`.

#### Добавляем вид-макет UserSettings

	$ nali view UserSettings

редактируем шаблон
```html
<div class="settingsBar">
  <!--панель вкладок на страницы настроек-->
  <div class="tabs">
    <a class="search" href="/user/search">поиск</a>
    <!--ссылка на страницу настроек поиска-->
    <a class="person" href="/user/person">образ</a>
    <!--ссылка на страницу настроек образа-->
    <a class="sounds" href="/user/sounds">звуки</a>
    <!--ссылка на страницу настроек звука-->
    <a class="account" href="/user/account">аккаунт</a>
    <!--ссылка на страницу настроек аккаунта-->
  </div>
  <div class="marker"></div>
  <!--блок-маркер выбранной вкладки-->
</div>
<div class="contentBox">
  <div class="content">
    { yield }
  </div>
  <!--блок, в который будут вставляться страницы-вкладки-->
</div>
```
для прокрутки контента в нашем приложении мы будем использовать jQuery плагин [niceScroll](https://github.com/inuyaksa/jquery.nicescroll), скачиваем, кладем его в `vendor/client/javascripts/jquery.nicescroll.min.js` и подключаем, добавив в файл `app/client/javascripts/application.js.coffee` следующую инструкцию
```coffeescript
#= require jquery.nicescroll.min
```
**Настраиваем вид**
```coffeescript
Nali.View.extend UserSettings:

  layout: -> @my.viewInterface()
    # отображаем вид в макете UserInterface

  onShow: ->
    @_( 'a.settings' ).addClass 'button_active'
    # подсвечиваем кнопку настроек в тулбаре
    @yield.niceScroll railoffset: left: 14
    # включаем прокутку содержимого
    # @yield это jQuery объект с блоком div.content 

  onHide: ->
    @_( 'a.settings' ).removeClass 'button_active'
    # убираем подсветку кнопки настроек
    @yield.getNiceScroll().remove()
    # выключаем прокутку страниц настроек

  activeTab: ( selector ) ->
    @tabs      ?= @element.find '.settingsBar > .tabs'
    @tabsCount ?= @tabs.children().length
    @marker    ?= @element.find( '.settingsBar > .marker' ).width 100 / @tabsCount + '%'
    index       = @tabs.find( '.active' ).removeClass( 'active' ).end().find( selector ).addClass( 'active' ).index()
    @marker.css marginLeft: index / @tabsCount * 100 + '%'
    @yield[0].scrollTop = 0
    # выделяем выбранную вкладку, перематываем её вверх
```
добавляем оформление в файл `app/client/stylesheets/user/settings.css.sass`

#### Перенастраиваем вид UserSearch
Теперь, чтобы настройки поиска отображались в макете `UserSettings` нужно в виде `UserSearch` изменить методы `layout` и  `onShow`
```coffeescript
Nali.View.extend UserSearch:

  layout: -> @my.viewSettings()
  # вставляем в макет UserSettings, который в свою 
  # очередь вставится в макет UserInterface
  onShow:  ->
    @Application.setTitle 'Поиск'
    @activateRadio()
    @subscribeTo @my, 'update.how', @activateRadio
    @subscribeTo @my, 'update.who', @activateRadio
    @layout().activeTab '.search'
    # активируем вкладку "поиск" в макете UserSettings
```

Обновляем страницу - все как надо! Если вдруг плагин `niceScroll` не подключился необходимо остановить сервер и очистить кеш командой

	$ bundle exec rake client:cache:clean

или вручную удалить папку `tmp/cache`, затем запустить сервер и обновить страницу.

### Делаем настройки личного образа
На этой странице настроек пользователь сможет изменить личную иконку и свой ник. 
#### Добавляем вид UserPerson

	$ nali view UserPerson

редактируем шаблон, в нем у нас будет 

* поле ввода ника, его мы связываем со свойством `name` модели с помощью атрибута `bind="name"`, в результате при изменении ника он будет сохраняться на сервере сразу при потере фокуса полем ввода
* 12 иконок-образов из шрифта `Faceicons`, теги иконок нам сгенерирует `erb` шаблонизатор, поэтому расширение файла шаблона надо переименовать в `person.html.erb`

```html
<p>Ваше имя</p>
<input type="text" bind="name" />
<p>Образ</p>
<% ( 1..12 ).each do |i| %>
<div class="faceicon">
  <div class="icon">
    <i class="faceicon-{ @gender }<%= i %>"></i>
  </div>
  <div class="button">
    <a href="@@upgrade/image:<%= i %>" class="accept">выбрать</a>
  </div>
</div>
<% end %>
```
при нажатии на ссылку `выбрать` вид обработает её атрибут `href` и вызовет метод `upgrade` модели, передав ему объект `{image: 1}` (если была нажата первая ссылка), в результате атрибут `image` модели изменится и сразу сохранится на сервере.

**Настраиваем вид**
```coffeescript
Nali.View.extend UserPerson:

  layout: -> @my.viewSettings()
  # вставляем в макет UserSettings
  onShow: ->
    # при показе
    @Application.setTitle 'Образ'
    # меняем заголовок
    @layout().activeTab '.person'
    # активируем в макете вкладку "образ"
```
**Добавляем маршрут**
```coffeescript
Nali.Controller.extend Users:

  actions:
    default: 'index'

    before:
      '! auth': ->
        @redirect 'home' unless @Application.user?
    after:
      '! auth': ->
        @collection.freeze().add @Application.user

    index:   ->

    search:  ->
      
    person:  ->
      # он аналогичен маршрутам index и search
```
**Настраиваем права на изменение**

Для этого в файле `app/server/models/access.yml` надо добавить свойства `name` и `image` в секцию `update` модели `User`, сразу же добавим туда свойство `sound`, т.к. дальше мы будем делать настройки звука.
```yaml
User:
  create:
  read:
    owner:   [ name, gender, color, image, search, online, who, how, sound, avatar ]
  update:
    owner:   [ name, image, who, how, sound ]
  destroy:
```

Добавляем стили, обновляем страницу, смотрим, радуемся - свойства меняются и сохраняются сразу на сервер, при смене иконки она автоматически меняется в тулбаре.

### Делаем настройки звука
Для звукового уведомления о входящем сообщении нужны были короткие звуковые файлы. Гугл привел меня к `jQuery` плагину [Ion.sound](https://github.com/IonDen/ion.sound), из которого я ~~честно спёр~~ позаимствовал все 25 рингтонов и сложил их в `public/sounds`. Для проигрывания мы напишем своё Nali-расширение.

#### Создаем расширение AudioNotice
В папке собственных библиотек создадим файл `lib/client/javascripts/audio_notice.js.coffee`
```coffeescript
Nali.extend AudioNotice:
  # расширяемся от объекта Nali
  initialize: ->
    @supported = if typeof Audio is 'function' then true else false
    # проверяем поддержку воспроизведения звука
    # в момент инициализации расширения

  list: [
    { name: 'Без звука',          file: null                  }
    { name: 'Капля воды 1',       file: 'water_droplet_2'     }
    # ... список звуков, сократил его
    { name: 'Щелчок',             file: 'snap'                }
    { name: 'Степлер',            file: 'staple_gun'          }
    { name: 'Стук',               file: 'tap'                 }
  ]

  play: ( index ) ->
    sound = @list[ +index ]
    unless @supported
      @Notice.error 'Извините, но ваш браузер не поддерживает воспроизведение звука'
    else if sound.file?
      unless sound.player?
        # создаем отдельный плеер для каждого звука
        sound.player     = new Audio
        sound.player.src = '/sounds/' + sound.file + @ext()
        sound.player.load()
      if sound.player.readyState
        # останавливаем плеер, вдруг он уже играет
        sound.player.pause()
        sound.player.currentTime = 0
      sound.player.play()
      # проигрываем звук

  ext: ->
    # определяем поддерживаемое расширение
    switch ( new Audio ).canPlayType( 'audio/mpeg' )
      when 'probably', 'maybe' then '.mp3'
      else                          '.ogg'
```
Подключаем наше расширение, добавив в файл `app/client/javascripts/application.js.coffee` инструкцию
```coffeescript
#= require audio_notice
```

#### Добавляем вид UserSounds

	$ nali view UserSounds

редактируем шаблон, в нем мы связываем поля `input:radio` со свойством `sound` модели, и делаем ссылки для предварительного прослушивания, при нажатии например на `@AudioNotice.play/1` произойдет вызов метода `play` нашего расширения `AudioNotice` с параметром `1`
```html
<% ( 0..25 ).each do |i| %>
<div class="sound">
  <% if i == 0 %>
  <div class="off"></div>
  <% else %>
  <a class="play" href="@AudioNotice.play/<%= i %>">
    <!--кнопочка play-->
    <i class="interface-play"></i>
  </a>
  <% end %>
  <div class="name">
    { @AudioNotice.list.<%= i %>.name }
    <!--название рингтона-->
  </div>
  <div class="switch">
    <label>
      <input type="radio" bind="sound" value="<%= i %>" />
    </label>
  </div>
</div>
<% end %>
```
здесь мы также прибегаем к помощи шаблонизатора `erb`, поэтому не забываем изменить расширение файла на `sounds.html.erb`.

**Настраиваем вид**
```coffeescript
Nali.View.extend UserSounds:

  layout: -> @my.viewSettings()
  # вставляем в макет UserSettings

  onShow: ->
    @Application.setTitle 'Звуки'
    # меняем заголовок
    @activateRadio()
    # вызываем функцию для начальной подсветки выбранных элементов
    @subscribeTo @my, 'update.sound', @activateRadio
    # подписываем эту функцию на изменение свойства sound модели
    @layout().activeTab '.sounds'
    # выделяем вкладку "звуки" в макете

  activateRadio: ->
    @element.find( '.checked' ) .removeClass 'checked'
    @element.find( 'input[type=radio]:checked' ).parent().addClass 'checked'
    # выделяем тег label активного элемента
    # у элементов input:radio своит css свойство display:none
```
Далее мы добавляем экшен `sounds` в контроллер `Users` также, как добавляли экшен `person`, маршрутом к нему будет соответственно `/user/sounds`. Настраиваем стили оформления, обновляем вкладку и вуаля - работает.

### Делаем настройки аккаунта
На этой странице пользователь будет иметь возможность создать автологин, выйти из аккаунта, либо вовсе его удалить

#### Добавляем вид UserAccount

	$ nali view UserAccount

редактируем шаблон
```html
<p>Автологин</p>
<small>Наш сервис не использует пароли доступа ...</small>
<center>
  <a class="accept" href="@@showBookmark">в закладки</a>
  <!--вызываем у модели метод showBookmark, который покажет вид UserBookmark-->
  <a class="accept" href="@@showEmail">на email</a>
  <!--вызываем у модели метод showEmail, который покажет вид UserEmail-->
</center>
<p>Выйти из аккаунта</p>
<small>Мы запоминаем Вас каждый раз ..."</small>
<center>
  <a class="accept" href="@@showLogout">выйти из аккаунта</a>
  <!--вызываем у модели метод showLogout, который покажет вид UserLogout-->
</center>
<p>Удалить аккаунт</p>
<small>В любое время вы можете прекратить использование сервиса ...</small>
<center>
  <a class="accept" href="@@showDelete">удалить аккаунт</a>
  <!--вызываем у модели метод showDelete, который покажет вид UserDelete-->
</center>
```
настраиваем вид

```coffeescript
Nali.View.extend UserAccount:

  layout: -> @my.viewSettings()
  # вставляем вид в макет UserSettings

  onShow:  ->
    @Application.setTitle 'Аккаунт'
    # меняем заголовок приложения
    @layout().activeTab '.account'
    # выделяем в макете вкладку "аккаунт"
```
оформляем вид, добавляем к нему маршрут ввиде экшена `account` в контроллере `Users`, обновляем страничку - работает, но нажатие на кнопки приводит к сообщениям в консоли типа:

*Method "showEmail" not exists*
*Method "showLogout" not exists*
*Method "showDelete" not exists*
*Method "showBookmark" not exists*

Дело в том, что это методы отображения видов `UserEmail`, `UserLogout`, `UserDelete` и `UserBookmark` соответственно, которых в данный момент еще не существует, сгенерируем их

	$ nali view UserEmail
	$ nali view UserLogout
	$ nali view UserDelete
	$ nali view UserBookmark

Каждый вид будет являться popup окном.

#### Настроим отправку ссылки автологина на email
Вид `UserEmail` будет диалогом отправки, отредактируем его шаблон
```html
<div class="wrapper">
  <!--обертка с display:table-cell; vertical-align:middle; position:absolute-->
  <div class="dialog">
    <!--окно диалога, всегда будет по центру-->
    <p>
      <b>Введите email</b><br />
      <small>Мы не запоминаем Ваши личные данные</small>
    </p>
    <form action="@@emailSend">
      <!--submit формы будет передавать её данные в метод emailSend модели-->
      <input type="text" name="email" /><br/>
      <input type="submit" class="accept" value="отправить" />
      <a class="deny" href="@hide">закрыть</a>
      <!--эта ссылка будет закрывать окно диалога-->
    </form>
  </div>
</div>
```
сам вид будет выглядеть следующим образом
```coffeescript
Nali.View.extend UserEmail:

  insertTo: -> '.UserInterface'
  # место назначения - блок div.UserInterface
  events: [
    'hide on click at    .wrapper'
    # закрываем диалог при клике вне его блока
    'notHide on click at .dialog'
    # останавливаем всплытие события при клике на блоке диалога
    # иначе событие всплывет до .wrapper и диалог закроется
  ]

  notHide: ( event ) ->
    event.stopPropagation()
```
в модель `User` добавляем метод отправки 
```coffeescript
  emailSend: ( { email } ) ->
  # получаем email из формы
    if /^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,4})+$/.test email
      # отправляем на сервер запрос на отправку email
      @query 'users.to_email', email: email, =>
        # если отправка прошла успешно скрываем диалог, выводим уведомление
        @hideEmail()
        @Notice.info 'Кнопка автологина отправлена на ' + email
    else @Notice.warning 'Введите правильный e-mail'
    # если email не валидный выводим предупреждение
```

**Настраиваем серверную часть**

Для отправки email будем использовать **gem mail**, добавим его в **Gemfile**. В будущем мы разместим наше приложение на [Heroku](https://www.heroku.com/). Создаем там аккаунт, связываем его с локальным git-репозиторием, добавляем аддон `SendGrid`. К своему аккаунту я дополнительно зарегистрировал и привязал домен anonim.am. Теперь если в консоли выполнить 

	$ heroku config

мы увидим параметры конфигурации среди которых будут `SENDGRID_USERNAME` и  `SENDGRID_PASSWORD` вынесем их в отдельный файл-инициализатор `config/initializers/app_env_vars.rb`

```ruby
ENV[ 'SENDGRID_PASSWORD' ] = '347dfasf87'
ENV[ 'SENDGRID_USERNAME' ] = 'app3214231@heroku.com'
```
добавим этот файл в `.gitignore`, он нужен нам только в локальном репозитории для того, чтобы отладить майлер. В `production` эти переменные уже будут в окружении. 

Настройки майлера мы также расположим в отдельном инициализаторе `config/initializers/mailer.rb`
```ruby
Mail.defaults do
  
  delivery_method :smtp, {
    address:             'smtp.sendgrid.net',
    port:                '587',
    domain:              'heroku.com',
    user_name:           ENV[ 'SENDGRID_USERNAME' ],
    password:            ENV[ 'SENDGRID_PASSWORD' ],
    authentication:      :plain,
    enable_starttls_auto: true
  }
  
end
```
Файлы из `config/initializers` подключаются в алфавитном порядке, поэтому на момент инициализации майлера переменные `SENDGRID_USERNAME` и  `SENDGRID_PASSWORD` уже будут в окружении.

Теперь создадим шаблон нашего сообщения с кнопкой автологина, поместим его в `app/server/templates/mail.html.erb`
```html
<div style="">
  <b style="">Здравствуйте, <%= @user.name %>!</b>
  <div style="">
    <p style="">
      Чтобы войти в свой аккаунт на сервисе анонимного общения anonim.am, нажмите кнопку
    </p>
    <a href="http://anonim.am/user/auth/<%= @user.token %>" style="" target="_blank">Войти</a>
  </div>
</div>
```
Тут все просто - в одном месте мы подставляем имя, в другом токен пользователя. Для большей наглядности я удалил содержимое атрибутов `style`. Роутер клиентской части уже знает как обработать ссылку, мы это настроили, когда делали аутентификацию.

Теперь нам осталось добавить в `UsersController` метод для отправки email, но для начала создадим фильтр, проверяющий аутентифицирован ли клиент. Вынесем его в `ApplicationController`, поскольку многие будущие методы других контроллеров также будут требовать аутентифицированности клиента.

```ruby
class ApplicationController

  protected

  def check_auth
    stop unless @user = client[ :user ]
    # если в хранилище клиента нет модели юзера 
    # останавливаем обработку запроса
  end

end
```
Теперь добавим метод `to_email` в `UsersController` и определим `before` фильтр `check_auth`

```ruby
# encoding: utf-8
class UsersController < ApplicationController
  
  include Nali::Controller
  
  before_except :create, :auth do check_auth end
  # конструкция определяет выполнение метода check_auth перед
  # всеми методами контроллера кроме create и auth, т.е.
  # этот фильтр будет выполняться не только перед методом to_email
  # но и перед методами save и destroy, которыми наш контроллер
  # расширяет модуль Nali::Controller, если подумать то эти 
  # операции также должны требовать аутентифицированности клиента
  
  def create
    # ...
  end
  
  def auth
    # ...
  end
  
  def to_email
    if ( email = params[ :email ] ) =~ /^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,4})+$/
      # проверяем переданный email
      require 'erb'
      # подключаем шаблонизатор erb
      email_body = ERB.new( File.read( 'app/server/templates/email.html.erb' ) ).result binding
      # рендерим тело сообщения
      Mail.deliver do
        to      email
        from    'Сервис анонимного общения <robot@anonim.am>'
        subject 'Кнопка автологина ( anonim.am )'
        html_part do
          content_type 'text/html; charset=UTF-8'
          body email_body
        end
      end
      # отправляем email
      trigger_success
      # вызываем на клиенте success-callback
    end
  end
  
end
```
Финальным штрихом добавляем стили оформления в `app/client/stylesheets/user/email.css.sass`, обновляем страничку, заходим в настройки аккаунта, жмем на кнопку "на email" и видим popup окно ввода email адреса. Вводим неправильный email или ничего не вводим, жмем "отправить" - видим предупреждающее уведомление (это работает модель Nali.Notice, да да именно модель - она заранее создана и идет в комплекте поставки, позже мы немного перенастроим её под себя). Вводим правильный email, жмем "отправить" и вуаля - письмо уходит, popup окно закрывается и всплывает информационное уведомление об успешности совершенных действий.

#### Настроим добавление ссылки автологина в закладки

Диалогом добавления закладки будет вид `UserBookmark`, он также будет popup окном как и `UserEmail`, отредактируем его шаблон

```html
<div class="wrapper">
  <div class="dialog">
    <p>
      <b>Создание закладки</b><br>
      Нажмите <b>{ =hotkeys }</b> и сохраните свою персональную 
      закладку, либо добавьте её через меню закладок своего браузера, 
      после чего закройте это окно.
    </p>
    <a class="accept" href="@hide">закрыть</a>
  </div>
</div>
```
Хелпер `hotkeys` поможет нам отображать горячие клавиши сохранения закладки в зависимости от операционной системы и браузера пользователя.

Сам вид будет иметь следующий код

```coffeescript
Nali.View.extend UserBookmark:

  insertTo: -> '.UserInterface'
  # также как и UserEmail вставляем в блок div.UserInterface
  events: [
    'hide on click at    .wrapper'
    'notHide on click at .dialog'
  ]
  # делаем так, чтобы вид скрывался при клике вне окна диалога
  notHide: ( event ) ->
    event.stopPropagation()

  helpers:
    hotkeys: ->
      # на основе юзер-агента определяем горячие клавиши 
      # создания закладки
      ua = navigator.userAgent.lower()
      switch
        when 'mac'       in ua then 'Command/Cmd + D'
        when 'konqueror' in ua then 'Ctrl + B'
        else                        'Ctrl + D'

  onShow: ->
    # при показе вида 
    @Application.setTitle 'anonim.am'
    # меняем заголовок - он будет заголовком закладки
    @Router.changeUrl 'user/auth/' + @Cookie.get 'token'
    # меняем адрес в адресной строке на адрес автологина

  onHide: ->
    # при скрытии вида 
    @Application.setTitle 'Аккаунт'
    # меняем обратно заголовок и адрес
    @Router.changeUrl 'user/account'
```
Добавляем стили оформления в `app/client/stylesheets/user/bookmark.css.sass`, проверяем - все работает, едем дальше...

#### Настроим возможность выйти из аккаунта

Вид `UserLogout` будет управлять диалоговым окном, в котором мы предупредим пользователя, что для последующего входа ему потребуется ссылка автологина и предоставим на выбор две кнопки - продолжить или отменить, отредактируем его шаблон
```html
<div class="wrapper">
  <div class="dialog">
    <p>
      <b>Выйти из аккаунта?</b><br>
      Осторожно! Если у Вас нет закладки или кнопки автологина 
      создайте их иначе Вы больше не сможете зайти
    </p>
    <a class="accept" href="@query/users.logout">выйти</a>
    <!--при нажатии будет отправлен запрос в метод logout-->
    <!--серверного UsersController'a-->
    <a class="deny" href="@hide">отменить</a>
  </div>
</div>

```
Код самого вида будет достаточно прост и похож на два предыдущих
```coffeescript
Nali.View.extend UserLogout:

  insertTo: -> '.UserInterface'

  events: [
    'hide on click at    .wrapper'
    'notHide on click at .dialog'
  ]

  notHide: ( event ) ->
    event.stopPropagation()
```
Стили будут располагаться в `app/client/stylesheets/user/logout.css.sass` и также будут аналогичны стилям видов `UserEmail` и `UserBookmark`. Единственное, что нам осталось сделать это настроить сам выход из аккаунта, для начала добавим пару методов в серверную модель `User`
```ruby
  def my_clients
    # выбираем всех подключенных клиентов, у которых 
    # в хранилище содержится текущая модель
    clients
      .select { |client| client[ :user ] and client[ :user ] == self }
      .each { |client| yield( client ) if block_given? }
      # выполняем для каждого блок если он есть
  end

  def offline
    # переводим профиль юзера в оффлайн если нет ни одного
    # клиента аутентифицированного под этим профилем
    if my_clients.length == 0
      self.update online: false
      self.sync
      # синхронизируем модель со всеми следящими за ней клиентами
    end
  end
```
Теперь добавим метод `logout` в серверный `UsersController`
```ruby
  def logout
    client.all_tabs { |tab| tab.call_method( :logout, @user ).reset }
    # на всех вкладках-клиентах, вызовем logout в клиентской копии
    # модели @user и вернем клиентам девственное состояние методом reset
    @user.offline
    # отправим профиль юзера в оффлайн
  end
```
и в завершение добавим метод `logout` в клиентскую модель `User`
```coffeescript
  logout: ->
    @Cookie.remove 'token'
    # удаляем токен из cookie
    @Application.user = null
    # обнуляем свойство user объекта Nali.Application
    @redirect 'home'
    # переходим на домашнюю страницу
```
Вот и все, заходим в браузер, открываем настройки аккаунта жмем выйти - вышли. Входим, дублируем несколько вкладок, на одной выходим - все вышли, снова на любой входим - все вошли. Отлично, но...

**Что если пользователь просто закроет вкладку?**

В таком случае нам нужно просто перевести его профиль в оффлайн, вот тут нам снова пригодится метод `offline` модели `User`.  Для отслеживания активности клиентов в Nali есть модуль `Nali::Clients` предоставляющий 3 простых метода, доступных для настройки в `app/server/clients.rb`
```ruby
module Nali::Clients

  def client_connected( client )
    # этот вызывается при подключении нового клиента
  end

  def on_message( client, message )
    # этот при получении сообщения от клиента
  end

  def client_disconnected( client )
    # а этот вызывается при отключении клиента
  end

end
```
Когда закрывается браузер (или его вкладка) происходит отключение клиента и вызывается метод `client_disconnected` - он то нам и нужен
```ruby
  def client_disconnected( client )
    client[ :user ] and client[ :user ].offline
    # если в хранилище клиента есть модель user переводим её в оффлайн
  end
```

#### Настроим возможность удаления аккаунта

Диалоговым окном, предупреждающим о последствиях удаления аккаунта будет управлять вид `UserDelete`, отредактируем его шаблон
```html
<div class="wrapper">
  <div class="dialog">
    <p>
      <b>Удалить аккаунт?</b><br>
      Вы навсегда потеряете связь со своими собеседниками.
    </p>
    <a class="accept" href="@@destroy">удалить</a>
    <!--вызываем метод destroy модели-->
    <a class="deny" href="@hide">отменить</a>
  </div>
</div>
```
он очень похож на предыдущий как и его стили. Код самого вида будет полностью идентичен коду вида `UserLogout`, поэтому я не буду его здесь приводить. 

Если сейчас попробовать удалить аккаунт, то ничего не выйдет - у нас на это нет прав. Добавим их, открываем `app/server/models/access.yml`
```yaml
User:
  create:
  read:
    owner:   [ name, gender, color, image, online, avatar, search, who, how, sound ]
  update:
    owner:   [ name, image, who, how, sound ]
  destroy:
```
и в секцию `destroy` добавляем разрешение на удаление для  владельца `owner`
```yaml
User:
  create:
  read:
    owner:   [ name, gender, color, image, online, avatar, search, who, how, sound ]
  update:
    owner:   [ name, image, who, how, sound ]
  destroy:
    owner:
```
теперь при попытке удалить аккаунт - он удаляется, но серверная модель `User` продолжает находиться в хранилище клиента, а клиентская в `Nali.Application.user`, чтобы это исправить надо перед удалением произвести процедуру выхода из аккаунта, открываем модель `User` добавляем в нее колбек `before_destroy`
```ruby
  before_destroy do
    my_clients { |client| client.call_method( :logout, self ).reset }
    # всем подключенным клиентам отправляем команду на вызов метода
    # logout в текущей модели, сбрасываем клиент к дефолтному состоянию
    self.dialogs.each { |dialog| dialog.destroy }
    # удаляем за собой все диалоги, они в свою очередь удалят контакты, сообщения
    # и, прикрепленные к ним, фотографии
  end
```
Проверяем - все отлично! С разделом настроек мы закончили!

#### Перезагрузка закешированной модели User

В хранилище подключенного клиента находится модель юзера, под которой он аутентифицирован. Очень важно постоянно поддерживать её в актуальном состоянии, для этого после каждого обновления надо запускать перезагрузку моделей в хранилищах клиентов. Добавим колбек `after_update` в серверную модель `User`
```ruby
  after_update do
    my_clients { |client| client[ :user ].reload }
  end
```
это избавит нас от кучи головной боли, когда вроде бы код написан правильно, но работает не так, как ожидается, а получасовой поиск причины приводит к тому, что у нас просто устаревшая копия модели.

#### Всплывающее меню смены оформления

Кнопочка-палитра в верхней панели будет показывать всплывающее окошко с семью вариантами цветового оформления нашего интерфейса, отвечать за это окно будет вид `UserColor`, создадим его

	$ nali view UserColor

Для генерации семи ссылок смены цвета воспользуемся шаблонизатором `ERB` на стороне сервера, переименуем расширение файла шаблона в `color.html.erb` и отредактируем его 

```html
<p>
  <b>Изменить оформление.</b><br>
  Цветовая гамма чата будет обновлена в соответствии с Вашим выбором.
</p>
<% %w(red orange yellow green azure blue violet ).each do |color| %>
<a class="<%= color %>" href="@@upgrade/color:<%= color %>"></a>
<% end %>
```
в результате клиент будет получать шаблон следующего вида
```html
<p>
  <b>Изменить оформление.</b><br>
  Цветовая гамма чата будет обновлена в соответствии с Вашим выбором.
</p>
<a class="red" href="@@upgrade/color:red"></a>
<a class="orange" href="@@upgrade/color:orange"></a>
<a class="yellow" href="@@upgrade/color:yellow"></a>
<a class="green" href="@@upgrade/color:green"></a>
<a class="azure" href="@@upgrade/color:azure"></a>
<a class="blue" href="@@upgrade/color:blue"></a>
<a class="violet" href="@@upgrade/color:violet"></a>
<!--каждая ссылка будет вызывать метод upgrade модели,-->
<!--передавая ему объект типа {color: 'red'}, этот метод-->
<!--изменяет свойство модели и сразу сохраняет изменения на сервере-->
```
в файле `app/client/stylesheets/user/color.css.sass` мы описываем внешний вид нашего всплывающего меню, задаем ему `position: absolute`, `z-index` больше нуля, параметрами `top` и `left` подстраиваем его положение под кнопкой открытия и добавляем псевдо элемент `before`, внешний вид которого оформляем ввиде стрелки указателя на нажатую кнопку.

**Настроим сам вид**

Отрываем файл `app/client/javascripts/view/user/color.js.coffee`, правим
```coffeescript
Nali.View.extend UserColor:

  hideDelay: 200
  # добавим задержку перед удалением представления со страницы,
  # чтобы успела отработать анимация скрытия

  insertTo: -> '.UserInterface'
  # вставляем в конец блока div.UserInterface

  events: 'hide on click at a'
  # при нажатии на любую из ссылок (их семь) внутри окна скрываем его
  # т.е. пользователь выбрал цвет - он сразу сменился и окно само скрылось
  
  onShow: ->
    @element.addClass 'show'
    # изначально представление имеет css свойство opacity: 0, добавление класса 
    # show плавно изменит его до 1 за 0.2 секунды, используя css transitions
    @_( 'a.colors' ).addClass 'button_active'
    # подсветим нажатую кнопку-палитру
    @_( document ).on 'click.colors', ( event ) =>
      @hide() unless @_( event.target ).closest( 'div.UserColor' ).length
    # скроем окно при клике вне его области

  onHide: ->
    @element.removeClass 'show'
    # удалим класс show - окно плавно изменит прозрачность до нуля
    @_( 'a.colors' ).removeClass 'button_active'
    # отключим подсветку кнопки-палитры
    @_( document ).off 'click.colors'
    # отменим отслеживание события click.colors
```

**Настроим права доступа**

Теперь откроем файл `app/server/models/access.yml` и отредактируем права владельца `owner` модели `User` на изменение свойства `color`, просто добавив его в список остальных редактируемых свойств
```yaml
User:
  update:
    owner:   [ name, image, who, how, sound, color ] # сюда
```
Вот и все! Теперь при нажатии на ссылку, например с красным цветом, в модели происходит вызов `upgrade(color: 'red')`, что приводит к изменению свойства `color`, сохранению модели на сервер и генерации события `update.color`, за которым следит вид `UserInterface` этой же модели. Это вид перерисовывает свое представление, в шаблоне которого есть инструкция `{ @color }`, конкретно в `<div class="UserInterface { @color }">`. На месте этой инструкции появляется `red`, т.е. `<div class="UserInterface red">`, а это отдельный класс описывающий все нюансы красной цветовой гаммы оформления.

#### Меняем цвет иконки под тему оформления

Красиво будет если вместе с цветом оформления будет меняться и цвет иконки, для этого нам потребуется 8 одинаковых иконок, одна черного цвета - иконка по умолчанию и 7 иконок, каждая под свой цвет оформления.

![](./wiki/images/favicons.jpg)

Разместим их в `public/images/favicons` с именами  `black.ico`, `red.ico`, `orange.ico` и т.д.

Теперь откроем главный шаблон `app/client/templates/application.html.erb` и разместим тег подключения иконки по умолчанию

```html
<!doctype html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link id="favicon" rel="shortcut icon" href="images/favicons/black.ico" type="image/x-icon">
    <!--по умолчанию будет подключаться черная иконка-->
    <%= stylesheet_tag 'application' %>
    <%= templates_tags %>
    <%= javascript_tag 'application' %>
  </head>
  <body>
  </body>
</html>
```
Разноцветные иконки будут отображаться только у авторизованного пользователя, а его страницы всегда показываются в макете `UserInterface`, поэтому код на смену иконок мы разместим именно в нем, открываем `app/client/javascripts/views/user/interface.js.coffee` и вносим необходимые правки
```coffeescript
Nali.View.extend UserInterface:

  onShow: ->
    # при показе представления
    @subscribeTo @my, 'update.color', @changeFavicon
    # подписываем метод changeFavicon на событие update.color модели
    @changeFavicon()
    # вызываем его для первичной установки иконки
  
  onHide: ->
    # при скрытии показываем черную иконку
    @changeFavicon 'black'
    
  changeFavicon: ( color = @my.color ) ->
    # если цвет не определен - берем его из модели
    @_( '#favicon' ).replaceWith(
      '<link id="favicon" rel="shortcut icon" href="/images/favicons/' + color + '.ico" type="image/x-icon">'
    )
    # браузеры не реагируют на изменение атрибута href в теге 
    # поэтому для смены иконки надо менять весь тег
    # здесь @_ это тоже самое, что и $ - ссылка на объект jQuery
```
Сохраняем изменения, проверяем - теперь при смене цвета вместе с ним меняется и иконка, а при выходе из аккаунта устанавливается черная.

#### Делаем включение и выключение поиска

За это будет отвечать кнопка ввиде лупы в панели инструментов, нажатие на которую вызывает метод `toggleSearch` в модели `User`, добавим его, открываем `app/client/javascripts/models/user.js.coffee`, редактируем

```coffeescript
  toggleSearch: ->
    if @search then @deactivateSearch() else @activateSearch()
    # если включено - выключаем, если нет - включаем

  activateSearch: ->
    @upgrade search: @how unless @search
    # метод изменяет и сразу сохраняет на сервере свойство search
    # со значением из свойсва how (скольких искать), т.е. если how = 3
    # то search будет равно 3, а каждый найденный собеседник будет убавлять
    # его на 1, пока свойство search снова не станет равно нулю

  deactivateSearch: ->
    @upgrade search: 0 if @search
    # выключаем установив значение в ноль
```
В настройках доступа к моделям даем владельцу юзера возможность редактировать свойство `search`
```yaml
User:
  update:
    owner:   [ name, image, who, how, sound, color, search ] # тут
```
Теперь нам нужно, чтобы кнопка поиска подсвечивалась, если поиск включен и наоборот, т.е. реагировала на изменение свойства `search` модели. Заодно пускай она показывает количество собеседников, которых еще надо найти, для этого откроем шаблон `app/client/templates/user/interface.html` и в тег `a` нашей кнопки добавим блок `i.counter`, в котором выводится значение свойства `search`, а для активации/деактивации в атрибут `class` добавим инструкцию `{ @search? }`. Эта инструкция является как бы мини-хелпером, она следит за свойством `search` модели и если оно истинно, то на её месте появляется строка `search`, соответственно значение атрибута `class` становится `button search`, если ложно, то значение атрибута будет равно `button`. 
```html
<!--кнопка включения/выключения поиска-->
<a class="button { @search? }" href="@@toggleSearch">
  <i class="interface-search"></i>
  <i class="counter">{ @search }</i>
</a>
```
Стили оформления для тега `i.counter` задаем так, чтобы его было видно внутри лупы и только, когда у кнопки есть класс `search`
```sass
.button
  .counter
    display: none

.search
  color: white
  text-shadow: 0 0 3px white
  position: relative

  .counter
    display: initial
    position: absolute
    top: .5rem
    left: .9rem
    font: .9rem Arial, sans-serif
```


теперь если поиск включен кнопка подсвечивается и внутри лупы видно количество собеседников, которых еще предстоит найти.

#### Создаем контакты, диалоги и сообщения

Схема взаимодействия двух пользователей посредством диалога будет следующей

![](./wiki/images/dialogs_struct.png)

т.е. для каждой пары пользователей будет создаваться отдельный диалог, которому будут принадлежать сообщения и контакты, в нем учавствующие, за контактами будут стоять наши два пользователя. Для построения этой структуры нам потребуются три новых модели `Dialog`, `Contact` и `Message`.

**Создаем модель диалога**

	$ nali model Dialog
	$ bundle exec rake db:create_migration NAME=create_dialogs

Первая команда создаст нам заготовки клиентских и серверных моделей и диалогов, а вторая создаст болванку миграции - отредактируем ее

```ruby
class CreateDialogs < ActiveRecord::Migration
  def change
    create_table :dialogs do |t|
      t.timestamps # поля created_at и updated_at
    end
  end
end
```

**Создаем модель контакта**

	$ nali model Contact
	$ bundle exec rake db:create_migration NAME=create_contacts

Отредактируем миграцию
```ruby
class CreateContacts < ActiveRecord::Migration
  def change
    create_table :contacts do |t|
      t.belongs_to :user    # принадлежит юзеру-владельцу
      t.belongs_to :contact # принадлежит юзеру-контакту
      t.belongs_to :dialog  # принадлежит диалогу
      t.boolean    :active,  default: false # указывает на активность диалога
      t.integer    :counter, default: 0     # счетчик новых сообщений
      
      t.timestamps # поля created_at и updated_at
      
      t.index :user_id
    end
  end
end
```

**Создаем модель сообщения**

	$ nali model Message
	$ bundle exec rake db:create_migration NAME=create_messages

Миграция будет следующей

```ruby
class CreateMessages < ActiveRecord::Migration
  def change
    create_table :messages do |t|
      t.belongs_to :dialog # принадлежит диалогу
      t.belongs_to :user   # принадлежит юзеру-автору
      t.string     :text   # текст сообщения
      
      t.timestamps # поля created_at и updated_at

      t.index :user_id
      t.index :dialog_id
    end
  end
end
```
С миграциями мы закончили, запустим их для создания таблиц

	$ bundle exec rake db:migrate

и займемся настройкой серверных моделей. 

**Серверная модель диалога**

Определяем связи и уровни доступа
```ruby
class Dialog < ActiveRecord::Base

  include Nali::Model

  has_many :messages, inverse_of: :dialog, dependent: :destroy
  # имеет много сообщений
  has_many :contacts, inverse_of: :dialog, dependent: :destroy
  # имеет много контактов
  has_many :users,    through: :contacts
  # имеет много юзеров "сквозь" контакты

  def access_level( client )
    return :contact if user = client[ :user ] and self.users.include?( user )
    # клиент получает уровень доступа :contact,
    # если его юзер присутствует в списке юзеров диалога
    :unknown
  end

end
```

Настраиваем уровень доступа `contact` на чтение модели

```yaml
Dialog:
  create:
  read:
    contact: 
  update:
  destroy:
```
при такой настройке чтению будет подвергаться лишь поле `id`, а больше у нас ничего и нет.

**Серверная модель контакта**

Связи, валидации, уровни доступа
```ruby
class Contact < ActiveRecord::Base

  include Nali::Model

  belongs_to :user,    inverse_of: :contacts
  # принадлежит юзеру-владельцу
  belongs_to :contact, class_name: 'User'
  # принадлежит юзеру-контакту
  belongs_to :dialog,  inverse_of: :contacts
  # принадлежит диалогу

  validates :active,     inclusion: { in: [ true, false ] }
  # только true или false
  validates :counter,    numericality: { only_integer: true }
  # только число типа integer

  def access_level( client )
    return :owner if user = client[ :user ] and self.user_id == user.id
    # даем уровень доступа :owner, если юзер клиента - владелец контакта
    :unknown
  end

end
```
открываем `app/server/models/access.yml`, редактируем секцию `read` модели `Contact`
```yaml
Contact:
  create:
  read:
    owner:   [ contact, dialog, user_id, active, counter ]
  update:
  destroy:
```
при такой настройке синхронизация будет проходить следующим образом - сначала клиент получит модель юзера из свойства `contact`, затем модель диалога из свойства `dialog` и только потом он получит саму модель контакта со свойствами `contact_id`, `dialog_id`, `user_id`, `active` и `counter`. Свойства  `contact_id` и `dialog_id` установятся и передадутся автоматически т.к. модели в свойствах `contact` и `dialog` являются связями `belongs_to`. 

Стоит добавить, что модель `User` для такого взаимодействия надо немного модифицировать, т.е. добавить еще один уровень доступа `contact` и определить ему поля доступные для чтения, сделаем это

```ruby
class User < ActiveRecord::Base

  include Nali::Model
  
  has_many :contacts,       inverse_of: :user
  # имеет много контактов
  has_many :contacts_users, through: :contacts, source: :contact
  # имеет много юзеров "сквозь" контакты
  has_many :dialogs,        through: :contacts
  # имеет много диалогов "сквозь" контакты

  # ...
  
  def access_level( client )
    if user = client[ :user ]
      return :owner if user == self
      return :contact if self.contacts_users.include?( user )
      # выдаем уровень :contact если юзер в списке юзеров-контактов
    end
    :unknown
  end
    
end
```
настроим доступные для чтения поля
```yaml
User:
  read:
    contact: [ name, gender, color, image, online, avatar ]
    owner:   [ name, gender, color, image, online, avatar, search, who, how, sound ]
```
Здесь мы видим, что юзеры-контакты будут получать ограниченный список свойств по сравнению с владельцами - так и надо, им ни к чему знать какой у пользователя звук и какие настройки поиска. Мы видим, что владелец получает все свойства, что и контакт, плюс еще четыре дополнительных, поэтому для нагладности этот  код можно изменить следующим образом
```yaml
User:
  read:
    contact: [ name, gender, color, image, online, avatar ]
    owner:   [ +contact, search, who, how, sound ]
```
В Nali это называется смешивание уровней доступа. 

**Серверная модель сообщения**

Тут как обычно связи, валидации и уровни доступа

```ruby
class Message < ActiveRecord::Base

  include Nali::Model

  belongs_to :user
  # принадлежит юзеру
  belongs_to :dialog,        inverse_of: :messages
  # принадлежит диалогу
  has_many   :dialog_users,  through: :dialog, source: :users
  # список юзеров общающихся в диалоге

  validates :text,      length: { in: 1..1000 }
  # текст длиной от 1 до 1000 символов
  validates :user_id,   numericality: { only_integer: true }
  # только число типа integer
  validates :dialog_id, numericality: { only_integer: true }
  # только число типа integer

  def access_level( client )
    return :contact if user = client[ :user ] and self.dialog_users.include?( user )
    # выдаем уровень контакт, если юзер клиента находится в списке юзеров диалога
    :unknown
  end

end
```
Настраиваем чтение для уровня `contact`
```yaml
Message:
  create:
  read:
    contact: [ dialog_id, user_id, text ]
  update:
  destroy:
```
На этом с серверными моделями мы закончили.

#### Настраиваем клиентские модели

Клиентские модели в Nali также, как и серверные, позволяют устанавливать между собой связи 

**Модель диалога**

```coffeescript
Nali.Model.extend Dialog:
  
  hasMany: 'messages' 
  # устанавливаем связь с сообщениями, принадлежащими диалогу, 
  # связь происходит по свойству dialog_id
```
В модели у нас один атрибут - `id`, он устанавливается автоматически, поэтому описывать объект `attributes` не имеет смысла.

**Модель контакта**

```coffeescript
Nali.Model.extend Contact:

  belongsTo: [
    'user'
    # устанавливаем связь с юзером-владельцем
    # установка произойдет по свойству user_id 
    contact: model: 'user'
    # устанавливаем связь с юзером-контактом,
    # установка произойдет по свойству contact_id, 
    # здесь надо конкретно указать, что на другом
    # конце связи находится модель User, потому что 
    # иначе сработает автоматическое определение 
    # модели из имени связи и это будет модель Contact
    'dialog'
    # устанавливаем связь с диалогом
    # установка произойдет по свойству dialog_id 
  ]

  attributes:
    contact_id: # id юзера-контакта
      format:  'number'
    user_id:    # id юзера-владельца
      format:  'number'
    dialog_id:  # id диалога
      format:  'number'
    active:     # переключатель активности
      default:  true
      format:  'boolean'
    counter:    # счетчик новых сообщений
      default: 0
      format:  'number'
```

**Модель сообщения**

```coffeescript
Nali.Model.extend Message:

  belongsTo: [ 'user', 'dialog' ]
  # принадлежит юзеру и диалогу, связь установится
  # по свойствам user_id и dialog_id соответственно

  attributes:
    dialog_id:  # id диалога
      format:   'number'
    user_id:    # id юзера
      format:   'number'
    text:       # текст сообщения
      length:   in: [ 1..1000 ]
      #длиной от 1 до 1000 символов
```

#### Настраиваем поиск

Для этого в серверном контроллере `UsersController` создадим метод `search`, который будет отбирать нам пользователей согласно настроек поиска

```ruby
  def search
    if @user.search > 0
      # если у нас включен поиск переберем всех подключенных клиентов, возьмем
      # их юзеров (далее анонимов) и отберем подходящих под наши настройки поиска
      found = clients.map{ |client| client[ :user ] }.compact.select do |anonim|
        anonim != @user                                       and
        # если аноним не "наш" юзер
        anonim.search > 0                                     and
        # у него включен поиск
        @user.contacts_users.exclude?( anonim )               and
        # его нет в списке наших контактов
        ( anonim.who == 'all' or anonim.who == @user.gender ) and
        # он ищет всех, либо юзеров нашего пола
        ( @user.who == 'all' or @user.who == anonim.gender )
        # и мы ищем всех, либо юзеров его пола
      end
      
      # берем стольких скольких мы ищем
      found.first( @user.search ).each do |anonim|
        dialog   = Dialog.create
        # создаем новый диалог
        [
          @user.contacts.create( dialog: dialog, contact: anonim ),
          # создаем нашему юзеру новый контакт с ссылками на диалог и анонима
          anonim.contacts.create( dialog: dialog, contact: @user )
          # создаем анониму новый контакт с ссылками на диалог и нашего юзера
        ].each do |contact|
          # перебираем созданные контакты
          contact.user.update search: ( contact.user.search - 1 )
          # убавляем юзеру-владельцу счетчик поиска на единицу
          contact.user.sync
          # синхронизируем его со всеми, следящими за ним, клиентами
        end
      end

    end
  end
```
При входе пользователя в аккаунт с левой стороны должны отображаться его контакты, поэтому имеет смысл загружать их сразу с моделью юзера, для этого надо отредактировать права чтения для владельца `owner` в секции `read` модели `User`, добавив туда опцию `contacts`
```yaml
User:
  read:
    contact: [ name, gender, color, image, online, avatar ]
    owner:   [ +contact, search, who, how, sound, contacts ] # сюда
```
Таким образом после убавления счетчика поиска в методе `search` и дальнейшей синхронизации модели юзера, клиент-владелец вместе с ней получит и новые контакты. На первый взгляд может показаться, что при таких настройках каждая синхронизация будет сопровождаться передачей большого количества данных - это не так, сервер отправляет клиенту только новые и изменившиеся модели, актуальность которых отслеживается по свойству `updated_at`, вот почему важно в миграции добавлять `timestamps`.

Добавим запуск поиска в метод `activateSearch` клиентской модели `User`
```coffeescript
  activateSearch: ->
    @upgrade search: @how unless @search
    @query 'users.search'
```
и в метод `auth` серверного контроллера `UsersController`,
```ruby
  def auth
    if !client[ :user ] and @user = User.find_by_token( params[ :token ] )
      # ...
      search
    else
      trigger_failure
    end
  end
```
чтобы поиск нового собеседника запускался сразу после входа и при нажатии кнопки поиска.

Теперь сделаем так, чтобы поиск перезапускался при изменении настроек поиска, в частности опции "кого искать", для этого модифицируем колбек `after_update` модели `User`
```ruby
  after_update do
    my_clients do |client|
      client[ :user ].reload
      client.call_method( :activateSearch, self ) if self.search > 0 and self.who_changed?
      # если было изменено поле who и у юзера включен поиск
      # даем клиенту команду на его перезапуск
    end
  end
```
Все готово! Открываем два браузера, в обоих создаем пользователей, и сразу после входа последнего запускается поиск и они становятся контактами. Теперь если в консоли любого из них вывести таблицу контактов командой

	Nali.Model.Contact.table

мы увидим наш новоиспеченный контакт, связанный с диалогом и юзером-контактом, эти две модели синхронизировались автоматически.

#### Оформляем список контактов

Откроем шаблон вида `UserInterface` отредактируем содержимое блока `div.contacts`
```html
  <div class="contacts">
    <div class="contactsWrapper">
      { index of @contacts }
    </div>
  </div>
```
Инструкция `{ index of @contacts }` означает - покажи тут вид `index` каждой модели коллекции `contacts` расположенной в модели этого вида. Модель этого вида - `User` и в ней нет  списка контактов, добавим его установкой связи
```coffeescript
Nali.Model.extend User:

  hasMany: 'contacts'

  attributes:
    # ...
```
Также немного отредактируем методы `onShow` и `onHide` вида `UserInterface` добавив в них соответственно подключение и отключение прокрутки блока контактов
  
```coffeescript
  onShow: ->
    ( @contactsBox ?= @element.find '.contactsWrapper' ).niceScroll railalign: 'left'
    
  onHide: ->
    @contactsBox.getNiceScroll().remove()
```
Теперь создаем вид `ContactIndex`

	$ nali view ContactIndex

Редактируем его шаблон

```html
<a class="{ =online }" href="/dialog/{ @dialog_id }">
<!-- по умолчанию контакт будет серого цвета, но контакты -->
<!-- которые онлайн будут выделяться цветом, который у них выбран -->
  <span class="face">
    <i class="faceicon-{ @contact.gender }{ @contact.image }"></i>
    <!-- тут будет иконка юзера -->
  </span>
  <span class="name">{ @contact.name }</span>
  <!-- здесь его имя -->
  <span class="last { @counter? }">
    <i>{ @counter }</i>
    <!-- счетчик новых сообщений -->
    <i>&times;</i>
    <!-- крестик удаления контакта -->
  </span>
</a>
```

Добавляем хелпер `online` в вид `ContactIndex`

```coffeescript
Nali.View.extend ContactIndex:

  helpers:
    online: ->
      if @getOf @my.contact, 'online' then @getOf @my.contact, 'color' else ''
```
Добавляем стили в `app/client/stylesheets/contact/index.css.sass`, обновляем страничку и видим в левой панели наш контакт, причем, если в одном из браузеров произвести выход из аккаунта, либо закрыть вкладку, в другом контакт этого пользователя "потухнет" - станет серым, т.е. юзер ушел в оффлайн.

**Сортировка списка контактов**

Удобно будет, если контакты в списке будут упорядочены, т.е. в самом верху те от которых есть новые сообщения, затем те которые в онлайне, потом в оффлайне. Для этого в модели `User` перед показом вида `UserInterface` надо задать сортировку списка контактов

```coffeescript
Nali.Model.extend User:

  hasMany: 'contacts'

  beforeShow:
    interface: ->
      # перед показом вида UserInterface
      @contacts.order by: ( one, two ) ->
        # определяем функцию сортировки контактов
        switch
          when one.counter > two.counter                     then -1
          when one.counter < two.counter                     then  1
          # сначала по количеству входящих
          when one.contact.online and not two.contact.online then -1
          when not one.contact.online and two.contact.online then  1
          # затем по онлайну
          when one.contact.name  < two.contact.name          then -1
          when one.contact.name  > two.contact.name          then  1
          # по имени
          when one.contact.color < two.contact.color         then -1
          when one.contact.color > two.contact.color         then  1
          # и в последнюю очередь по цвету
          else 0
```
Все коллекции в Nali автоматически пересортировываются при изменениях в их моделях, а если модели коллекции показывают виды, то их представления также подвергаются сортировке. Т.е., например, если у контакта есть новые входящие сообщения - его вид `ContactIndex` автоматически поднимется вверх.

#### Оформляем диалог и сообщения

Создадим вид `DialogIndex`, в котором будут отображаться сами сообщения и форма ввода для их создания

	$ nali view DialogIndex

Отредактируем шаблон 

```html
<div class="messages">
  { index of @messages }
</div>
<!-- блок с сообщениями диалога -->
<!-- вид index (MessageIndex) моделей коллекции @messages -->
<!-- данная коллекция будет создана связью hasMany -->
<div class="build">
  { build of @message }
</div>
<!-- блок ввода нового сообщения -->
<!-- вид build (MessageBuild) модели @message -->
<!-- данную модель надо будет создать перед показом вида -->
```
Настроим вид
```coffeescript
Nali.View.extend DialogIndex:

  layout: ->
    @Application.user.viewInterface()
    # вставляем в макет UserInterface

  onShow: ->
    # при вставке представления на страницу
    @Application.setTitle 'Диалог'
    # меняем заголовок приложения
    @messagesBox = @element.find '.messages'
    @messagesBox.niceScroll mousescrollstep: 80
    # добавляем прокрутку сообщений

  onHide: ->
    # при удалении представления со страницы
    @messagesBox.getNiceScroll().remove()
    # удаляем прокрутку сообщений
```
Добавим стили в `app/client/views/dialog/index.js.coffee`.

Теперь, чтобы роутер смог найти маршрут на страницу диалога, нужно в клиентский контроллер `Dialogs` добавить соответствующий экшен

```coffeescript
Nali.Controller.extend Dialogs:

  actions:
    default: 'index'

    'index/id': ->
      # id это фильтр по которому будет отбираться коллекция
      @redirect 'home' unless @Application.user
      # переадресовываем пользователя на домашнюю страницу,
      # если он не авторизован
```
За форму ввода сообщения будет отвечать вид `MessageBuild` модели `Message`, экземпляр этой модели мы будем динамически создавать в модели диалога перед показом вида `DialogIndex` с помощью колбека `index` объекта `beforeShow`
```coffeescript
Nali.Model.extend Dialog:

  hasMany: [ 'contacts', 'messages' ]

  beforeShow:
    index: ->
      # сработает перед показом вида index (DialogIndex)
      @message ?= @Message.new dialog_id: @id, user_id: @Application.user.id
      # создаем новую модель Message, у которой будем показывать вид build
```

**Делаем форму ввода сообщения**

Для начала создадим вид `MessageBuild`

	$ nali view MessageBuild

Для генерации списка смайлов нам потребуется предварительно обработать шаблон на сервере, поэтому переименуем его расширение `build.html.erb` и отредактируем

```html
<form class="form" action="@@createMessage">
<!-- submit формы будет вызывать метод createMessage модели Message -->
  <div class="emoticons">
  <!-- кнопка открытия списка смайлов -->
    <button type="button">
      <i class="interface-emoticons"></i>
    </button>
  </div>
  <div class="message">
  <!-- поле ввода сообщения, связываем его со свойством text модели -->
    <textarea bind="text" placeholder="Ваше сообщение..." ></textarea>
  </div>
  <div class="send">
  <!-- кнопка отправки сообщения -->
    <button type="submit">
      <i class="interface-send"></i>
    </button>
  </div>
</form>
<div class="emoticons_list">
<!-- список смайлов целых 98 штук -->
  <% ( 1..98 ).each do |i| %>
  <i class="emoticon-<%= i %>"></i>
  <% end %>
</div>
```
Для оформления поля ввода, точнее для того, чтобы при вводе текста в нем не появлялась полоса прокрутки, а оно автоматически растягивалось будем использовать jQuery плагин `autosize`, берем его [тут](https://github.com/jackmoore/autosize), кладем сюда `vendor/client/javascripts/jquery.autosize.min.js`, подключаем в `app/client/javascripts/application.js.coffee` так `#= require jquery.autosize.min`.

Для вставки смайлов в позицию курсора сделаем небольшую jQuery функцию `insertAtCaret`, положим её в `lib/client/javascripts/jquery.functions.js.coffee` и подключим аналогично предыдущему плагину.

Теперь займемся самим видом `MessageBuild`
```coffeescript
Nali.View.extend MessageBuild:

  events: [
    'toggleEmoticons on click    at .emoticons'
    # открываем/закрываем список смайлов при клике на кнопку
    'pasteEmoticon   on click    at .emoticons_list i'
    # вставляем смайл в форму ввода при клике на него
    'formSubmit      on submit   at form'
    # вызываем formSubmit при отправке формы
    'sendByEnter     on keypress at textarea'
    # отслеживаем нажатие enter при вводе текста для отправки сообщения
    'addNewLine      on keydown  at textarea'
    # отслеживаем нажатие ctrl+enter для перехода на новую строку
  ]

  onShow: ->
    # при показе находим в представлении элементы формы, поля ввода и списка смайлов
    @form      ?= @element.find 'form'
    @textarea  ?= @form.find '.message textarea'
    @emoticons ?= @element.find '.emoticons_list'
    # к полю ввода применяем плагин autosize
    @textarea.autosize()

  onHide: ->
    # при скрытии представления закрываем список смайлов
    @hideEmoticons()

  formSubmit: ( event ) ->
    # при отправке сообщення закрываем смайлы
    @hideEmoticons() 
    # вызываем триггер плагина jquery.autosize
    @textarea.trigger 'autosize.resize'

  toggleEmoticons: ( event ) ->
    # открываем/закрываем список смайлов
    @hideEmoticons() or @showEmoticons()

  showEmoticons: ->
    # открываем список смайлов
    unless @emoticons.hasClass 'emoticons_show'
      @emoticons.addClass 'emoticons_show'
      setTimeout ( => @emoticons.niceScroll() ), 200
      # добавляем прокрутку после того, как отработает анимация открытия
      true
    else false

  hideEmoticons: ->
    # закрываем список смайлов
    if @emoticons.hasClass 'emoticons_show'
      @emoticons.removeClass 'emoticons_show'
      @emoticons.getNiceScroll().remove()
      true
    else false

  pasteEmoticon: ( event ) ->
    # вставляем смайл в поле ввода
    emoticon = String.fromCharCode 58880 + parseInt event.target.className.replace 'emoticon-', ''
    @textarea.insertAtCaret( emoticon ).trigger( 'change' ).trigger 'autosize.resize'
    # trigger( 'change' ) для того, чтобы обновилось связанное свойство модели

  sendByEnter: ( event ) ->
    if event.which is 13
      # если нажат enter отправляем форму
      @textarea.trigger 'change'
      @form.trigger 'submit'
      event.preventDefault()

  addNewLine: ( event ) ->
    if event.which is 13 and ( event.ctrlKey or event.metaKey )
      # если нажат ctrl+enter вставляем новую строку
      @textarea.insertAtCaret String.fromCharCode 10
```
Стили оформления размещаем в `app/client/stylesheets/message/build.css.sass`. Можно посмотреть на промежуточный резальтат - форма ввода уже работает.

**Оформляем внешний вид сообщения**

За это будет отвечать вид `MessageIndex`

	$ nali view MessageIndex

Его шаблон

```html
<div class="MessageIndex { @user.color }">
<!-- вставим цвет автора - он будет влиять на цвет смайлов -->
  <div class="name">{ =owner }:</div>
  <!-- имя автора сообщения, если своё, то "Я" -->
  <div class="text">{ +text }</div>
  <!-- тект сообщения, плюс значит вставляется как html -->
</div>
```
Сам вид
```coffeescript
Nali.View.extend MessageIndex:

  helpers:

    owner: ->
      if @my.user is @Application.user then 'Я' else @getOf @my.user, 'name'
      # имя автора сообщения, либо "Я" если оно своё

    text: ->
      text = '<p>'
      if @my.text?
        message = "#{ @my.text }".replace( /&/g, '&amp;' )
          .replace( /"/g, '&quot;' ).replace( /'/g, '&#039;' )
          .replace( /</g, '&lt;' ).replace( />/g, '&gt;' )
        # заменяем спецсимволы на html-сущности
        for sym in message
          code = sym.charCodeAt(0)
          if code in [ 58881..58978 ] then text += '<i>' + sym + '</i> '
          # оборачиваем смайлы в тег <i></i>
          else if code is 10          then text += '<br />'
          # заменяем перенос строки на <br />
          else                             text += sym
      text + '</p>'
      # оборачиваем все сообщение в тег <p></p>

  onShow: ->
    @my.dialog.viewIndex().scrollTo @
    # при показе даем команду виду index своего диалога на перемотку "до себя"
```
Добавим в вид `DialogIndex` метод `scrollTo`

```coffeescript
  scrollTo: ( message ) ->
    @messagesBox[0].scrollTop += message.element.height()
    # увеличиваем прокрутку контейнера сообщений на высоту сообщения
```
Стили располагаем в `app/client/stylesheets/message/index.js.coffee`

**Делаем отправку сообщений**

Для этого в клиентской модели `Message` надо добавить метод `createMessage`
```coffeescript
  createMessage: ->
    @text = @text.toString().trim().replace( /[\r|\n]+/g, '\n' ).replace /\ +/g, ' ' if @text
    # если было введено сообщение заменяем в нем 
    # множественные пробелы и переносы строк
    @query 'messages.create', dialog_id: @dialog_id, text: @text
    # отправляем запрос в метод create серверного MessagesController'a
    @update text: null
    # обнуляем значение свойства text, на это отреагирует форма ввода
    # в результате чего она очистится
```
Теперь надо настроить серверный `MessagesController`
```ruby
class MessagesController < ApplicationController

  include Nali::Controller

  before do check_auth end
  # проверяем аутентификацию перед каждым запросом
  before_only :create do check_dialog end
  # проверяем диалог перед методом create

  def create
    sync_new_message if @message = @dialog.messages.create( user: @user, text: params[ :text ] )
    # синхронизируем новое сообщение с участниками диалога, если его удалось создать
  end

  private

    def check_dialog
      stop unless @dialog = Dialog.find_by_id( params[ :dialog_id ] ) and @user.dialogs.include?( @dialog )
      # останавливаем запрос, если диалог не найден или он не наш
    end
  
    def sync_new_message
      @dialog.contacts.each do |contact|
        # перебираем контакты учавствующие в диалоге
        if contact.user != @user
          # у собеседников
          contact.user.my_clients { |client| client.notice :newmsg }
          # вызываем звуковое уведомление
          if !contact.active?
            # если контакт собеседника не активен (не открыт диалог с нами) 
            # увеличиваем счетчик входящих, сохраняем, синхронизируем
            contact.counter += 1
            contact.save
            contact.sync
          end
        end
        contact.user.my_clients { |client| client.sync @message }
        # синхронизируем сообщение со всеми клиентами каждого участника диалога
      end
    end

end
```
Для проигрывания звукового уведомления надо расширить стандартную модель `Notice` методом `newmsg`, для этого создаем файл `app/client/javascripts/models/notice.js.coffee` и редактируем его следующим образом
```coffeescript
Nali.Model.Notice.expand

  newmsg: ->
    @AudioNotice.play @Application.user.sound if @AudioNotice.supported
    # проигрываем звук выбранный в настройках
    # если это поддерживается браузером
```
Всё сохраняем, проверяем - отправляются, собеседнику приходят, счетчик увеличивается, теперь надо сделать, чтобы при открытии диалога загружалась история сообщений и сбрасывался счетчик новых.

**Загрузка истории и сброс счетчика новых сообщений**

Для начала добавим пару методов-переключателей активности в вид `ContactIndex`

```coffeescript
  activeModeOn: ->
    @element.addClass 'active'

  activeModeOff: ->
    @element.removeClass 'active'
```
Теперь в модель `Contact` добавим методы активации/деактивации
```coffeescript
  activate: ->
    @upgrade active: true, counter: 0
    # устанавливаем атрибут active в true, сбрасываем счетчик
    @viewIndex().activeModeOn()
    # даем команду виду index на включение режима активного контакта
    @

  deactivate: ->
    @upgrade active: false
    # устанавливаем атрибут active в false
    @viewIndex().activeModeOff()
    # даем команду виду index на выключение режима активного контакта
    @
```
Для того, чтобы изменения, проводимые методом `upgrade`, сохранялись на сервере нужно добавить соответствующие права владельцу контакта `owner` в секцию `update`

```yaml
Contact:
  update:
    owner:   [ active, counter ]
```
А, чтобы запретить неаутентифицированным пользователям обращаться к методам контроллера, нужно в  серверный `ContactsController` добавить соответствующий фильтр
```ruby
class ContactsController < ApplicationController

  include Nali::Controller

  before do check_auth end

end
```

В модели `Dialog` редактируем объекты `beforeShow` и `afterHide`, добавляя в них активацию/деактивацию контакта при открытии/закрытии диалога

```coffeescript
  beforeShow:
    index: ->
      # ...
      @contact().activate()

  afterHide:
    index: ->
      @contact()?.deactivate()
      
  contact: ->
    return contact for contact in @Application.user.contacts when contact.dialog_id is @id
    # возвращаем модель контакта, с которым общаемся
    null
```
Для загрузки истории сообщений с сервера воспользуемся системой селекторов. В клиентских моделях `Nali` присутствует метод `select`, который позволяет обратиться в селектор соответствующего серверного контроллера.

Загрузку истории мы будем проводить перед отображением диалога, для этого в модель `Dialog` добавим метод `loadHistory`, а  в метод `index` объекта `beforeShow` его вызов
```coffeescript
  beforeShow:
    index: ->
      # ...
      @messages.order by: 'created'
      # отсортируем сообщения по дате создания
      @loadHistory() unless @messages.length
      # загружаем историю, если коллекция пуста,
      # таким образом при повторном открытии диалога 
      # история не будет загружаться заново - она уже загружена

  loadHistory: ->
    @Message.select history: dialog_id: @id, offset: @messages.length
    # обращаемся в селектор history серверного MessagesController'a
    # передаем ему id диалога и сдвиг (он нам потребуется позже)
```
Теперь открываем серверный `MessagesController` и регистрируем селектор `history`
```ruby
class MessagesController < ApplicationController

  include Nali::Controller

  before do check_auth end
  # проверяем аутентификацию перед каждым запросом
  before_only :history, :create do check_dialog end
  # проверяем диалог перед селектором history и методом create

  selector :history do
    @dialog.messages.order( created_at: :desc ).limit( 20 ).offset params[ :offset ]
    # выбираем 20 последних сообщений, селектор должен возвращать
    # модель либо их коллекцию
  end
  # ...
```
А как же остальные сообщения? Вот тут то нам и потребуется параметр сдвига в селекторе. Откроем вид `DialogIndex` и навесим обработчик прокрутки области сообщений, так чтобы при полной прокрутке вверх нам загружалось еще 20 штук

```coffeescript
  onShow: ->
    # ...
    @messagesBox.on 'scroll', ( event ) => 
      @my.loadHistory() if event.currentTarget.scrollTop is 0
    # загружаем историю сообщений при полной прокрутке вверх

  onHide: ->
    @messagesBox.off()
    # убираем обработчики событий блока сообщений
```
При всех вызовах `loadHistory` в качестве сдвига передается количество уже загруженных сообщений, что позволяет загружать порциями только новые. 

**Оповещение о новом контакте и автооткрытие диалога с ним**

Когда система находит нам нового собеседника разумно будет уведомить об этом пользователя и сразу открыть новый диалог, для этого надо добавить новый метод в клиентскую модель `Contact`

```coffeescript
  fresh: ->
    @Notice.info 'Вам подобран новый собеседник'
    # выводим информационное уведомление
    @redirect 'dialog/' + @dialog_id
    # делаем переход на страницу диалога
```
теперь добавим в метод `search` серверного контроллера `UsersController` вызов метода `fresh` у нового контакта

```ruby
    [
      @user.contacts.create( dialog: dialog, contact: anonim ),
      anonim.contacts.create( dialog: dialog, contact: @user )
    ].each do |contact|
      # перебираем созданные контакты
      contact.user.my_clients{ |client| client.call_method :fresh, contact }
      # вызываем метод fresh модели contact на всех клиентах
      contact.user.update search: ( contact.user.search - 1 )
      contact.user.sync
    end
```
Теперь при создании нового контакта клиент будет выводить уведомление и открывать диалог с ним.

**Уведомление о наборе сообщения**

Довольно востребованная фишка - пришущий карандашик, как сигнализатор о том, что собеседник набирает сообщение, сделаем это.

Для начала откроем вид `MessageBuild` найдем событие отслеживающее нажатие клавиш

```coffeescript
Nali.View.extend MessageBuild:

  events: [
    # ...
    'sendByEnter on keypress at textarea'
  ]
```
и добавим сюда еще один обработчик 
```coffeescript
Nali.View.extend MessageBuild:

  events: [
    # ...
    'sendByEnter, writesMessage on keypress at textarea'
  ]
```
код обработчика будет следующим
```coffeescript
  writesMessage: ( event ) ->
    if event.which isnt 13 and ( newLastTime = new Date().getTime() ) - ( @lastWriteTime ?= 0 ) > 3000
      # если нажат не enter и от последнего запроса прошло более 3-х секунд
      @lastWriteTime = newLastTime
      @query 'dialogs.writes'
      # отправляем на сервер новый запрос в метод writes контроллера DialogsController
```
В серверный `DialogsController` добавляем метод `writes`
```ruby
class DialogsController < ApplicationController

  include Nali::Controller

  before do check_auth end

  def writes
    @user.contacts.where( active: true ).each do |contact|
      # находим диалог, в который мы пишем
      contact.dialog.contacts.each do |contact|
        if contact.user_id != @user.id and contact.active?
          contact.user.my_clients { |client| client.call_method :writes, contact.dialog }
          # и в модели диалога на клиентах собеседника вызываем метод writes
        end
      end
    end
  end

end
```
и одноименный метод создаем в клиентской модели `Dialog`
```coffeescript
  writes: ->
    @viewIndex().showWrites()
    # вид index покажи нам карандашик 
```
Теперь загуглим подходящую нам анимацию карандашика и положим в `public/images/dialog/pencil.gif`. Добавим немного html кода в шаблон вида `DialogIndex`
```html
<div class="messages">
  { index of @messages }
</div>
<div class="build">
  { build of @message }
</div>
<div class="writes">
  <img src="/images/dialog/pencil.gif" alt="" />
</div>
```
и дополним сам вид методами показа и скрытия анимации
```coffeescript
  showWrites: ->
    clearTimeout @writesTimer if @writesTimer?
    # удаляем таймаут если он есть
    @writesBox ?= @element.find '.writes'
    @writesBox.addClass 'show_writes'
    # показываем карандашик
    @writesTimer = setTimeout ( => @hideWrites() ), 3500
    # устанавливаем таймаут 3,5 сек. на его скрытие
    @

  hideWrites: ->
    clearTimeout @writesTimer if @writesTimer?
    # удаляем таймаут если он есть
    @writesBox?.removeClass 'show_writes'
    # скрываем карандашик
    @writesTimer = null
    @
```
Вот и все, теперь наш собеседник знает, когда мы ему пишем.

#### Удаление диалога

Процедура удаления диалога будет начинаться с нажатия на крестик у активного контакта, при этом будет выскакивать диалог для подтверждения своих намерений.

Для начала откроем вид `ContactIndex` и добавим обработчик события нажатия на крестик

```coffeescript
Nali.View.extend ContactIndex:

  events: 'deleteDialog on click at .last i:nth-child(2)'
  # вызывать метод deleteDialog при клике на второй блок <i> в 
  # блоке с классом .last - это и есть крестик

  deleteDialog: ( event ) ->
    @my.showDelete()
    # заставляем модель показать вид ContactDelete
    event.preventDefault()
    event.stopPropagation()
    # прерываем всплытие и действие по умолчанию 
```
Теперь создаем вид `ContactDelete` - он будет обычным popup окном

	$ nali view ContactDelete

Его шаблон

```html
<div class="wrapper">
  <div class="dialog">
    <p>
      <b>Удалить диалог?</b><br>
      Ваша переписка будет удалена, Вы потеряете связь с собеседником возможно навсегда.
    </p>
    <a class="accept" href="@@delete">удалить</a>
    <!-- вызываем метод delete модели -->
    <a class="deny" href="@hide">отменить</a>
  </div>
</div>
```
Код вида достаточно прост
```coffeescript
Nali.View.extend ContactDelete:

  insertTo: -> '.UserInterface'
  # вставляем в блок div.UserInterface

  events: [
    'hide on click at    .wrapper'
    # скрываем при клике на обертку
    'notHide on click at .dialog'
    # не скрываем при клике на сам диалог
  ]

  notHide: ( event ) ->
    event.stopPropagation()
```
Добавляем стили в `app/client/stylesheets/contact/delete.css.sass` и пару методов в модель `Contact`
```coffeescript
  delete: ->
    # этот метод вызовется при нажатии на кнопку "удалить"
    @destroyInitiator = true
    # это поможет нам ответить на вопрос - мы удаляем или нас удаляют
    @dialog.destroy()
    # удаляем диалог - это повлечет за собой удаление контактов и сообщений
    @hideDelete()
    # закрываем окно ContactDelete
  
  onDestroy: ->
    # этот колбек автоматически вызывается при удалении модели
    @Notice.info "#{ @contact.name } больше не хочет общаться с Вами, диалог удален" unless @destroyInitiator
    # выводим уведомление если нас удалили
    @user.activateSearch() unless @user.contacts.length
    # активируем поиск, если у юзера больше нет контактов
    @redirect 'user' if @active
    # переходим на страницу /user, если диалог был активным
```
Открываем `app/server/models/access.yml` и добавляем разрешение на удаление диалога для контактов в нем учавствующих
```yaml
Dialog:
  destroy:
    contact:
```
Последним штрихом обновим контакты закешированные в моделях `User`, которые хранятся в клиентах, откроем серверную модель `Contact` и добавим в нее колбек `after_destroy`
```ruby
  after_destroy do
    self.user.my_clients { |client| client[ :user ].contacts.reload }
    # после удаления перебираем всех клиентов своего юзера
    # и обновляем закешированные у них контакты
  end
```
Открываем наши два браузера и удаляем диалог в одном из них - в другом всплывет уведомление. Включаем поиск - они снова добавились.

#### Доработаем вид UserIndex

Сейчас у нас эта страница пуста. Добавим на нее информацию о количестве собеседников, а также рекомендацию включить поиск для добавления новых. Для начала отредактируем шаблон представления
```html
<div class="UserIndex { =stylize }">
  <!-- херпер stylize будет переключать видимость блока .select и  -->
  <!-- блока .search, а также его подблоков с помощью css -->
  <div class="select">
    <i class="interface-chat"></i>
    <!-- @name это имя юзера, @contacts.length - количество собеседников -->
    <p>{ @name }, у Вас { @contacts.length } собеседник{ =ending }.
      Хотите нового? Включите поиск и мы найдем Вам его!
    </p>
    <!-- херпер ending будет выводить правильное окончание -->
    <!-- в зависимости от количества собеседников -->
  </div>
  <div class="search">
    <i class="interface-search"></i>
    <p>{ @name }, у Вас нет собеседников.</p>
    <p>Секундочку, мы подбираем Вам нового.</p>
    <p>
      Включите поиск и мы найдем Вам нового.<br /><br />
      <a class="accept" href="@@activateSearch">включить</a>
      <!-- activateSearch - метод включения поиска, который мы уже реализовали -->
    </p>
  </div>
</div>
```
Теперь добавим херперы `stylize` и `ending` в вид `UserIndex`
```coffeescript
  helpers:
    stylize: ->
      if @getOf @my.contacts, 'length'
        @Application.setTitle 'Диалоги'
        # если у юзера есть контакты - устанавливаем заголовок "Диалоги"
        # и в представлении показываем блок div.select
        'show_select'
      else
        @Application.setTitle 'Поиск'
        # если контактов нет - устанавливаем заголовок "Поиск"
        # и в представлении показываем блок div.search
        'show_search_' + if @getMy 'search' then 'on' else 'off'
        # причем если поиск включен показываем "Секундочку, мы подбираем Вам нового.",
        # а если выключени - "Включите поиск и мы найдем Вам нового."

    ending: ->
      c = @my.contacts.length
      [ 'ов', '', 'а', 'а', 'а' ][ if ( c % 100 > 4 and c % 100 < 20) then 0 else if c % 10 < 5 then c % 10 else 0 ]
      # хелпер будет выводить правильное окончание - 1 контакт, 3 контакта, 5 контактов
```


#### Перенастроим уведомления

Добавим немного анимации при их отображении, для этого создадим 3 файла

- `app/client/javascripts/views/notice/info.js.coffee`
- `app/client/javascripts/views/notice/error.js.coffee`
- `app/client/javascripts/views/notice/warning.js.coffee`

В них мы переопределим методы и свойства стандартных видов, код будет везде аналогичным, поэтому покажу его на примере вида `NoticeInfo`

```coffeescript
Nali.View.NoticeInfo.expand
  # метод expand позволяет переопределять существующие
  # и добавлять новые методы и свойства

  hideDelay: 200
  # устанавливаем задержку перед удалением представления 
  # со страницы, чтобы упела отработать анимация скрытия

  insertTo: -> '.UserInterface'
  # вставляем в div.UserInterface

  onShow: ->
    @element.addClass 'show'
    # при показе добавляем класс с анимацией
    setTimeout ( => @hide() ), 3000
    # через 3 секунды скрываем уведомление

  onHide: ->
    @element.removeClass 'show'
```
В стили вида `app/client/stylesheets/notice/info.css.sass` добавляем переходы и класс `show`

```sass
@import compass/css3/transition

.NoticeInfo
  position:      absolute
  z-index:       99
  bottom:        1rem
  right:         2rem
  width:         55%
  background:    rgba(35, 35, 35, 0.95)
  border-radius: 0.3rem
  box-shadow:    0px 2px 5px rgba(0, 0, 0, 0.7)
  color:         #58EB96
  padding:       1.3rem
  opacity: 0
  pointer-events: none
  +transition( opacity 0.2s ease-in, margin-bottom 0.2s ease-out )

.show
  opacity: 1
  margin-bottom: 1rem
``` 
Теперь наши уведомления показываются с приятной анимацией.

#### Делаем фотогаллерею

Она будет предоставлять нам возможность загружать, хранить, просматривать, удалять фотографии, отправлять их в активный диалог, а также создавать из них аватарки.

Для хранения фотографий мы будем использовать сервис [Cloudinary](http://cloudinary.com). Этот сервис бесплатно предоставляет 2GB для хранения изображений. Для взаимодействия с хранилищем имеется **gem cloudinary**. Добавляем его в наш **Gemfile** и производим установку. После регистрации на сервисе в разделе **Dashboard > Account Details** мы увидим 3 жизненно важных параметра - **Cloud name**, **API Key**, **API Secret**, выносим их в наш инициализатор `config/initializers/app_env_vars.rb`

```ruby
ENV[ 'CLOUDINARY_CLOUD' ]  = 'anonim-am'
ENV[ 'CLOUDINARY_KEY' ]    = '685685345346'
ENV[ 'CLOUDINARY_SECRET' ] = 'lkjnFLkjosdf7fds9SDFlknj4_L70'
# здесь уже находятся секретные ключи почты
ENV[ 'SENDGRID_PASSWORD' ] = '347dfasf87'
ENV[ 'SENDGRID_USERNAME' ] = 'app3214231@heroku.com'
```
Затем создаем инициализатор `config/initializers/cloudinary.rb` 
```ruby
Cloudinary.config do |config|

  config.cloud_name = ENV[ 'CLOUDINARY_CLOUD' ]
  config.api_key    = ENV[ 'CLOUDINARY_KEY' ]
  config.api_secret = ENV[ 'CLOUDINARY_SECRET' ]

end
```
На будущее создаем эти переменные в production окружении на heroku

	 heroku config:set CLOUDINARY_CLOUD=anonim-am
	 heroku config:set CLOUDINARY_KEY=685685345346
	 heroku config:set CLOUDINARY_SECRET=lkjnFLkjosdf7fds9SDFlknj4_L70

**Создаем модель фотографии**

	$ nali model Photo
	$ bundle exec rake db:create_migration NAME=create_photos

Отредактируем миграцию

```ruby
class CreatePhotos < ActiveRecord::Migration
  def change
    create_table :photos do |t|
      t.belongs_to :user
      # принадлежит юзеру
      t.string     :secret, limit: 32
      # это будет строка типа '1417534914/to81j2raz9fuhwdasnnm' 
      # где до слеша это версия, после него - public_id

      t.timestamps

      t.index :user_id
    end
  end
end
```
Мигрируем и настраиваем серверную модель

```ruby
class Photo < ActiveRecord::Base

  include Nali::Model

  belongs_to :user, inverse_of: :photos
  # принадлежит юзеру

  after_destroy do
    remove_photo
    # после удаления модели - удаляем фото с сервиса cloudinary
  end

  def remove_photo
    Cloudinary::Api.delete_resources [ self.secret.split( '/' )[1] ]
    # удаляем фотографию из облака, из параметра secret берем только public_id
  end

  def access_level( client )
    if user = client[ :user ]
      return :owner if self.user_id == user.id
      # возвращаем уровень owner, если юзер владелец фотографии
    end
    :unknown
  end

end
```
В модель `User` добавляем связь с фотографиями и методы для работы с аватаром

```ruby
  has_many :photos, inverse_of: :user, dependent: :destroy

  def replace_avatar( avatar )
    # меняем аватар
    remove_avatar_image
    # удаляем текущую картинку из облака
    update avatar: avatar
    # меняем значение поля avatar на новое
  end

  def remove_avatar
    # удаляем аватар
    remove_avatar_image
    # удаляем текущую картинку из облака
    update avatar: nil
    # меняем значение поля avatar на nil
  end
  
  private
  
    def remove_avatar_image
      # удаляем текущую картинку из облака если поле avatar не пустое
      #  из параметра avatar берем только public_id
      if self.avatar then Cloudinary::Api.delete_resources [ self.avatar.split( '/' )[1] ] end
    end
```

**Серверный PhotosController**

```ruby
class PhotosController < ApplicationController

  include Nali::Controller

  before do check_auth  end
  # проверяем аутентификацию перед каждым запросом
  before_only :upload_photo, :upload_avatar do upload_image end
  # перед созданием новой фотографии или аватара загружаем изображение в облако

  def upload_photo
    photo = @user.photos.create secret: image_secret
    # создаем и сохраняем новую модель фотографии
    @user.my_clients { |client| client.sync photo }
    # синхронизируем её со всеми нашими клиентами
    trigger_success
    # вызываем на текущем клиенте success-callback
  end

  def upload_avatar
    @user.replace_avatar image_secret
    # меняем аватар у пользователя
    @user.sync
    # синхронизируем его со всеми клиентами
    trigger_success
    # вызываем на текущем клиенте success-callback
  end

  private

    def upload_image
      stop unless @uploaded = Cloudinary::Uploader.upload( params[ :image ] )
      # останавливаем запрос если загрузка изображения провалилась
      # params[ :image ] - это строка data url
    end

    def image_secret
      "v#{ @uploaded[ 'version' ] }/#{ @uploaded[ 'public_id' ] }"
      # создаем параметр secret для модели фотографии
    end

end
``` 

**Клиентская модель фотографии**

В ней мы определим атрибуты, установим связь с владельцем и определим метод `url`, возвращающий ссылку на изображение с заданными параметрами - это уже возможности сервиса **Сloudinary**

```coffeescript
Nali.Model.extend Photo:

  belongsTo: 'user'
  # принадлежит юзеру
  
  attributes:
    user_id:
      format:  'number'
    secret:
      length:  is: 32

  url: ( width, height, limit = true ) ->
    # в первом случае фотография будет вписана в прямоугольник 
    # заданных размеров, это нам потребуется для полноэкранного 
    # просмотра, во втором изображение впишется в прямоугольник 
    # по своей минимальной стороне с фокусом на лица людей, 
    # лишнее будет обрезано, это пригодится для превьюшек
    [ m, w, h ] = if limit then [ 'limit',        Math.floor( width ), Math.floor( height ) ]
    else                        [ 'fill,g_faces', Math.ceil( width ),  Math.ceil( height )  ]
    'http://res.cloudinary.com/anonim-am/image/upload/c_' + m + ',w_' + w + ',h_' + h + '/' + @secret + '.jpg'
```

**Загрузка фотографий**

За это будет отвечать вид `PhotoBuild`

	$ nali view PhotoBuild

Его шаблон будет достаточно прост
```html
<div class="dropBox">
  <!-- область для перетаскивания фотографий -->
  <p>
    Загрузить фотографию<br/>
    <small>перетащите фото сюда или нажмите для выбора</small>
  </p>
  <p>Отпустите фотографии</p>
</div>
<div class="progressBar">
  <!-- индикатор состояния обработки/загрузки -->
  <div class="progress"></div>
  <div class="event">Обработка изображений...</div>
  <div class="event">Загрузка...</div>
</div>
<!-- поле выбора фотографий с display:none -->
<input type="file" multiple />
```
Вид будет давать нам возможность загружать одну или несколько фотографий одновременно путем их перетаскивания или выбора в файловом менеджере. Для экономии траффика перед отправкой фотографий на сервер они будут предварительно обрабатываться на клиенте (уменьшаться в размерах). 

```coffeescript
Nali.View.extend PhotoBuild:

  events: [
    # навешиваем обработчики на события элементов представления
    'onDrop      on drop      at .dropBox'
    'onDragEnter on dragenter at .dropBox'
    'onDragOver  on dragover  at .dropBox'
    'onDragLeave on dragleave at .dropBox'
    'selectFile  on click     at .dropBox'
    'onSelect    on change    at input[type=file]'
  ]

  onShow: ->
    @progressIndicator = @element.find '.progressBar .progress'
    # элемент индикатор прогресса
    @dropBox           = @element.find '.dropBox'
    # дроп-область
    @selectField       = @element.find 'input[type=file]'
    # элемент формы для выбора изображений через файл-менеджер

  onDragEnter: ( event ) ->
    event.stopPropagation()
    @dropBox.addClass 'dragenter'
    # когда файл перетаскивается на дроп-область добавляем ей класс
    # dragenter - это скроет основной текст и покажет "Отпустите фотографии"

  onDragLeave: ( event ) ->
    event.stopPropagation()
    @dropBox.removeClass 'dragenter'
    # когда курсор с файлом уходит с дроп-области удаляем у нее класс dragenter

  onDragOver: ( event ) ->
    event.preventDefault()
    event.stopPropagation()
    # когда курсор с файлом "гуляет" над дроп-областью ничего не делаем,
    # только останавливаем действия по умолчанию

  selectFile: ( event ) ->
    event.stopPropagation()
    @selectField.click()
    # при клике на дроп-область имитируем клик на элементе формы, что
    # приведет к открытию файл-менеджера

  onDrop: ( event ) ->
    event.preventDefault()
    event.stopPropagation()
    # когда перетаскиваемые файлы отпустили над дроп-областью
    @dropBox.removeClass 'dragenter'
    # удаляем у нее класс dragenter и начинаем обработку файлов
    @prepareImages Array::slice.call event.originalEvent.dataTransfer.files

  onSelect: ( event ) ->
    event.stopPropagation()
    # аналогично начинаем обработку файлов при их выборе через файл-менеджер
    @prepareImages Array::slice.call event.target.files

  prepareImages: ( files ) ->
    if files.length > 10 then @Notice.info 'Пожалуйста, не загружайте более 10-ти фотографий одновременно'
    # не даем загружать более 10-ти файлов
    else if images = @checkImages files
      # если файлы являются изображениями начинаем их обработку
      @prepareStart images
    @    

  checkImages: ( files ) ->
    # проверяем являются ли файлы изображениями
    for file in files
      ext = file.name.split( '.' ).reverse()[0].lower()
      # разрешаем только типы jpg, png, gif
      unless ext in [ 'jpg', 'png', 'gif' ] and file.type in [ 'image/jpeg', 'image/png', 'image/gif' ]
        # если хоть один файл не проходит проверку - выводим предупреждение и возвращаем false
        @Notice.info 'Загружать разрешено только изображения'
        return false
    files

  prepareStart: ( images ) ->
    # начинаем обработку изображений
    @element.addClass 'preparing'
    # добавляем представлению класс preparing - это скроет дроп-область 
    # и покажет индикатор прогресса с надписью "Обработка изображений"
    @prepared     = []
    # массив уже обработанных изображений
    @prepareCount = images.length
    # количество изображений для обработки
    for image in images
      # перебираем изображения, читаем каждое через FileReader
      reader = new FileReader()
      reader.onload = ( event ) => @resizeImage event.target.result
      # как только изображение прочитано начинаем изменять его размеры
      reader.readAsDataURL image
    @

  resizeImage: ( dataUrl ) ->
    # изменяем размер изображения
    image = new Image()
    image.onload = ( event ) =>
      img = event.target
      [ width, height ] = @getNewSize img.width, img.height
      # вычисляем новые размеры
      canvas            = document.createElement 'canvas'
      # создаем холст этих размеров
      canvas.width      = width
      canvas.height     = height
      context           = canvas.getContext '2d'
      context.drawImage img, 0, 0, width, height
      # отрисовываем наше изображение с новыми размерами на холст
      @prepared.push canvas.toDataURL 'image/jpeg'
      # добавляем изображение ввиде строки data url в массив обработанных
      @prepareProgress()
      # завершаем ресайз изображения сдвигом индикатора прогресса
    image.src = dataUrl

  getNewSize: ( width, height ) ->
    # вычисляем новые размеры изображения, исходя из максимума в 800px по стороне 
    max = 800
    switch
      when height >= width and height > max then [ Math.round( max * width / height ), max ]
      when height <= width and width > max  then [ max, Math.round( max * height / width ) ]
      else                                       [ width, height ]

  prepareProgress: ->
    # сдвигаем индикатор прогресса расчитывая его размер исходя из
    # количества обрабатываемых и уже обработанных изображений
    width = ( @prepared.length ) / @prepareCount * 100 + '%'
    @progressIndicator[0].style.width = width
    @prepareEnd() if @prepared.length is @prepareCount
    # завершаем обработку изображений, если количество 
    # обрабатываемых равно количеству обработанных
    @

  prepareEnd: ->
    # при завершении обработки изображений возвращаем 
    # индикатор прогресса в исходное состояние
    @progressIndicator[0].style.width = '0%'
    @element.removeClass 'preparing'
    # удаляем у представления класс preparing
    @uploadStart()
    # и начинаем загрузку изображений на сервер
    @

  uploadStart: ->
    @uploadedCount = 0
    # устанавливаем количество уже загруженных изображений в ноль
    @element.addClass 'uploading'
    # добавляем представлению класс uploading - это отобразит
    # индикатор прогресса с надписью "Загрузка...",
    # далее перебираем обработанные изображения и
    @query( 'photos.upload_photo', image: image, => @uploadProgress() ) for image in @prepared
    # отправляем каждое ввиде строки data url на сервер 
    # в метод upload_photo контроллера PhotosController
    # в качестве success колбека навешиваем выполнение метода uploadProgress
    @

  uploadProgress: ->
    @uploadedCount += 1
    # сдвигаем индикатор прогресса расчитывая его размер исходя из
    # количества загруженных и обработанных (загружаемых) изображений
    width = ( @uploadedCount ) / @prepared.length * 100 + '%'
    @progressIndicator[0].style.width = width
    @uploadEnd() if @prepared.length is @uploadedCount
    # завершаем загрузку изображений, если количество 
    # загружаемых равно количеству обработанных

  uploadEnd: ->
    @prepared = []
    # освобождаем массив prepared
    @progressIndicator[0].style.width = '0%'
    # возвращаем индикатор прогресса в исходное состояние
    @element.removeClass 'uploading'
    # удаляем у представления класс uploading
    # загрузка изображений завершена
```
Стили вида как обычно расположились в соответствующем месте `app/client/stylesheets/photo/build.css.sass`

**Предпросмотр фотографий**

При открытии галлереи пользователь будет видеть превьюшки всех своих фотографий, у каждой из них за это будет ответственнен вид `PhotoPreview`, шаблон которого до безумия прост

```html
<div class="preview"></div>
```
впрочем как и сам вид
```coffeescript
Nali.View.extend PhotoPreview:

  onShow: ->
    @preview ?= @element.find '.preview'
    @preview.css backgroundImage: 'url(' + @my.url( @element.width(), @element.height(), false ) + ')'
    # при вставке представления на страницу находим блок div.preview 
    # и добавляем ему css-свойство background-image с ссылкой на
    # картинку нужных размеров
```
тут мы используем ранее определенный метод `url` для получения ссылки на изображение.

**Фотогаллерея**

Настало время создать саму галлерею. Управлять ею будет вид `UserPhotos`, в представлении которого будут кнопки управления, превьюшки загруженных фотографий и область для загрузки новых, создаем этот вид и редактируем его шаблон

```html
<div class="wrapper">
  <div class="photos">
    <div class="selectionInfo">
      <div>
        <p>{ =selectedCount }</p>
        <!-- в режиме выбора фотографий тут будет количество отмеченных -->
      </div>
    </div>
    <div class="build">
      { build of @photo }
    </div>
    <!-- представление вида PhotoBuild для загрузки новых фотографий -->
    <div class="avatarInfo">
      <div>
        <p>Выберите фото для аватара</p>
      </div>
    </div>
    <div class="previews">
      { preview of @photos }
    </div>
    <!-- превьюшки существующих фотографий -->
    <div class="tools">
      <div class="notSelected">
        <a href="@avatarModeOn" class="accept">аватар</a>
        <a href="@selectModeOn" class="accept">отметить</a>
        <a href="@hide" class="deny">закрыть</a>
        <!-- начальное меню управления -->
      </div>
      <div class="forSelected">
        <a href="@@deleteSelectedPhotos" class="accept">удалить</a>
        <a href="@@sendSelectedPhotos" class="accept">отправить</a>
        <a href="@selectModeOff" class="deny">отменить</a>
        <!-- меню управления выбранными фотографиями -->
      </div>
      <div class="forAvatar">
        <a href="@avatarModeOff" class="deny">отменить</a>
        <!-- меню в режиме выбора фото для аватара -->
      </div>
    </div>
  </div>
</div>
```
затем настраиваем сам вид
```coffeescript
# app/client/javascripts/views/user/photos.js.coffee

Nali.View.extend UserPhotos:

  insertTo: -> '.UserInterface'
  # вставляем в div.UserInterface

  events: [
    'hide on click at    .wrapper'
    # скрываем при клике на обертку
    'notHide on click at .photos'
    # не скрываем при клике на окно
  ]

  helpers:
    selectedCount: ->
      if count = @getOf @my.selectedPhotos, 'length'
        'Отмечено ' + count + ' фото'
      else 'Нажмите на фото, чтобы отметить его'
      # хелпер выводящий количество отмеченных фотографий

  onShow: ->
    # при вставке представления на страницу 
    @_( 'a.photos' ).addClass 'button_active'
    # подсвечиваем кнопку открытия галлереи
    @photosBox ?= @element.find '.previews'
    @photosBox.niceScroll cursorborder: '1px #333 solid'
    # добавляем блоку с фотографиями прокрутку

  onHide: ->
    # при удалении представления со страницы
    @_( 'a.photos' ).removeClass 'button_active'
    @cancelIsClose = false
    @selectModeOff()
    @avatarModeOff()
    # отключаем все режимы, удаляем прокрутку
    @photosBox.getNiceScroll().remove()

  notHide: ( event ) ->
    event.stopPropagation()

  selectModeOn: ->
    # включаем режим выбора фотографий
    if @my.photos.length
      @element.find( '.photos' ).addClass 'selectionMode'
      @my.photos.selectModeOn()
      # вызываем у коллекции проксированный метод 
      # он будет определен в модели Photo
    else @Notice.info 'Для начала загрузите фотографии'
    @

  selectModeOff: ->
    # выключаем режим выбора фотографий
    @element.find( '.photos' ).removeClass 'selectionMode'
    @my.photos.selectModeOff()
    @

  avatarModeOn: ->
    # включаем режим выбора фотографии для аватара
    if @my.photos.length
      @element.find( '.photos' ).addClass 'avatarMode'
      @my.photos.avatarModeOn()
    else @Notice.info 'Для начала загрузите фотографии'
    @

  avatarModeOff: ->
    # выключаем режим выбора фотографии для аватара
    if @cancelIsClose then @hide()
    else
      @element.find( '.photos' ).removeClass 'avatarMode'
      @my.photos.avatarModeOff()
    @
```
Для того, чтобы у коллекции фотографий можно было вызвать методы `selectModeOn`, `selectModeOff`, `avatarModeOn`, `avatarModeOff` нужно определить их в модели `Photo`, как проксированные методы. В Nali это делается очень просто - надо имя метода начать с подчеркивания
```coffeescript
# app/client/javascripts/models/photo.js.coffee

  _selectModeOn: ->
    @viewPreview().selectModeOn()

  _selectModeOff: ->
    @update selected: false
    @viewPreview().selectModeOff()

  _avatarModeOn: ->
    @viewPreview().avatarModeOn()

  _avatarModeOff: ->
    @viewPreview().avatarModeOff()
```
Каждый из этих методов вызывает одноименный метод в виде `PhotoPreview`, которые мы сразу же добавляем 
```coffeescript
# app/client/javascripts/views/photo/preview.js.coffee

  selectModeOn: ->
    if @visible
      @selectMode = true
      @element.addClass 'select_mode'

  selectModeOff: ->
    if @visible
      @selectMode = false
      @element.removeClass 'select_mode'

  avatarModeOn: ->
    if @visible
      @avatarMode = true
      @element.addClass 'avatar_mode'

  avatarModeOff: ->
    if @visible
      @avatarMode = false
      @element.removeClass 'avatar_mode'
```
Css-классы `select-mode` и `avatar-mode` определяют внешний вид превьюшки в разных режимах. А свойства `@selectMode` и `@avatarMode` нам потребуются для определения действия, которое нужно совершить при клике на превьюшку в соответствующем режиме. Добавим в вид `PhotoPreview` обработчик события клика на представлении
```coffeescript
# app/client/javascripts/views/photo/preview.js.coffee

Nali.View.extend PhotoPreview:

  events: 'onClick on click'

  onClick: ( event ) ->
    event.stopPropagation()
    if @selectMode
      @element.toggleClass 'select_mode'
      @my.toggleSelected()
      # если включен режим выбора фотографий
      # переключаем у модели свойство selected
    else if @avatarMode
      @my.user.viewPhotos().avatarModeOff()
      @my.showAvatar()
      # если включен режим создания аватара 
      # выключаем его и показываем вид PhotoAvatar, 
      # который будет ответственнен за его создание
    else
      @my.user.showSlides @my.user.photos, @my
      # в противном случае начинаем показ всех фотографий в 
      # в полный экран, начиная с текущей, за это будет отвечать
      # вид UserSlider
```
Для переключения свойства `selected` добавим метод `toggleSelected` в модель `Photo`
```coffeescript
# app/client/javascripts/models/photo.js.coffee

  toggleSelected: ->
    @update selected: if @selected then false else true
```
А для того, чтобы всегда иметь актуальную коллекцию отмеченных фотографий определим в модели `User` свойство `selectedPhotos`, причем, учитывая то, что свойство это нужно нам только при открытой галлерее, пускай оно создается в момент её открытия.
```coffeescript
# app/client/javascripts/models/user.js.coffee

Nali.Model.extend User:

  hasMany: [ 'contacts', 'photos' ]
  # добавим юзеру связь с фотографиями

  beforeShow:
    photos: ->
      @photo = @Photo.new user_id: @id
      # у этой модели будет показыватсся вид PhotoBuild
      @photos.order by: 'created', desc: true
      # определим сортировку фотографий в обратном порядке по дате создания
      @selectedPhotos ?= @photos.where selected: true
      # коллекция отмеченных фотографий
```
Финальным штрихом на этом этапе мы добавляем стили оформления и  права на чтение фотографии
```yaml
# app/server/models/access.yml

Photo:
  read:
    owner:   [ user_id, secret ]
```
Заходим в браузер открываем галлерею, загружаем несколько фотографий - все работает, нажимаем кнопку "отметить" или "аватар" - включаются соответствующие режимы. 

**Удаление фотографий**

Наша галлерея уже позволяет нам выделить одну или несколько фотографий, их удаление будет происходить путем нажатия кнопки "удалить", что приведет к вызову метода `deleteSelectedPhotos` модели `User`, добавим его
```coffeescript
# app/client/javascripts/models/user.js.coffee

  deleteSelectedPhotos: ->
    if @selectedPhotos?.length then @showDeletePhotos()
    # если есть выделенные фотографии показываем окно подтверждения
    # в котором кнопка "удалить" вызовет метод deletePhotos
    else @Notice.info 'Выберите фото для удаления'
    # если выделенных фотографий нет показываем предупреждение

  deletePhotos: ->
    if @selectedPhotos?.length
      photo.destroy() for photo in @selectedPhotos
    # если есть выделенные фотографии удаляем их
    @viewPhotos().selectModeOff()
    # выключаем режим выделения
    @hideDeletePhotos()
    # скрываем окно подтверждения удаления
```
За окно подтверждения удаления фотографий будет отвечать вид `UserDeletePhotos`, он ничем особенным не отличается от видов `UserDelete` и `UserLogout` поэтому процесс его создания я приводить не буду.

Для окончательной настройки удаления необходимо владельцу фотографии добавить соответствующие права

```yaml
# app/server/models/access.yml

Photo:
  destroy:
    owner:
```
Пробуем удалить - все отлично.

**Делаем слайдер**

Он позволит нам просматривать фотографии в полноэкранном режиме, отвечать за него будет вид `UserSlider`, создаем его и редактируем шаблон

```html
<!-- app/client/templates/user/slider.html -->

<div class="slider">
  <!-- кнопка открытия предыдущей фотографии -->
  <a href="@prev" class="prev">
    <i class="interface-prev"></i>
  </a>
  <!-- сам слайд -->
  <div class="slide_wrapper">
    <div class="slide"></div>
  </div>
  <!-- кнопка закрытия слайдера -->
  <a href="@hide" class="close">
    <i class="interface-close"></i>
  </a>
</div>
```
Настраиваем вид
```coffeescript
# app/client/javascripts/views/user/slider.js.coffee

Nali.View.extend UserSlider:

  insertTo: -> '.UserInterface'
  # вставляем в блок div.UserInterface

  events: 'next on click at .slide'
  # при клике на слайд показываем следующий

  onShow: ->
    # при показе представления
    @slide ?= @element.find '.slide'
    # находим блок куда будет вставляться фотография
    @slideW = @slide.width()
    @slideH = @slide.height()
    # отпределяем его размеры
    @startSlider()
    # и запускаем слайдер

  onHide: ->
    # при скрытии слайдера удаляем показанную фотографию
    # и свойства @current и @slides
    @slide.html ''
    delete @current
    delete @slides

  setSlides: ( @slides, @current ) ->
    # перед показом слайдов устанавливаем показываемый список
    # и стартовый слайд
    @

  startSlider: ->
    # начинаем показ слайдов с показа текущего и
    # прелоада следующего и предыдущего
    @showSlide()
    @preload @nextSlide()
    @preload @prevSlide()
    @

  showSlide: ->
    @slide.html '<img src="' + @current.url( @slideW, @slideH ) + '" alt="" />'
    # показываем слайд просто вставляя тег картинки в блок div.slide

  next: ( event ) ->
    event.stopPropagation()
    # показываем следующий слайд
    @current = @nextSlide()
    # делаем его текущим
    @showSlide()
    # вставляем его на страницу
    @preload @nextSlide()
    # и прелоадим следующий

  prev: ->
    # показываем предыдущий слайд
    @current = @prevSlide()
    # делаем его текущим
    @showSlide()
    # вставляем его на страницу
    @preload @prevSlide()
    # и прелоадим тот, что перед ним

  nextSlide: ->
    if ( slide = @slides[ @slides.indexOf( @current ) + 1 ] )? then slide else @slides[0]
    # возвращаем следующий слайд от текущего

  prevSlide: ->
    if ( slide = @slides[ @slides.indexOf( @current ) - 1 ] )? then slide else @slides[ @slides.length - 1 ]
    # возвращаем предыдущий слайд от текущего

  preload: ( slide ) ->
    # прелоадим изображение нужного слайда
    image     = new Image
    image.src = slide.url @slideW, @slideH
    @
```
Показ слайдов будет начинаться при клике на превьюшку фотографии вызовом метода `showSlides` модели `User`, определим его
```coffeescript
# app/client/javascripts/models/user.js.coffee
      
  showSlides: ( slides, start ) ->
    @viewSlider().setSlides( slides, start ).show()
    # устанавливаем список слайдов, стартовый слайд и показываем вид
```
Вот и все готово, можно порадоваться финалу еще одного этапа.

**Делаем создание аватара**

Этим будет заниматься вид `PhotoAvatar`, позволяющий выделить область на картинке и получить её координаты, создаем его с помощью генератора и редактируем шаблон

```html
<!-- app/client/templates/photo/avatar.html -->

<div class="avatarInfo">Выделите область для аватара</div>
<!-- сама фотография будет тут -->
<div class="photo"></div>
<!-- кнопка обрезки -->
<a href="@crop" class="accept">готово</a>
<!-- кнопка отмены -->
<a href="@hide" class="deny">отменить</a>
```
Непосредственно обрезкой будет заниматься jQuery плагин [jCrop](https://github.com/tapmodo/Jcrop), скачиваем, кладем его код в `vendor/client/javascripts/jquery.Jcrop.min.js`, а стили в `vendor/client/stylesheets/jquery.Jcrop.min.css`.

Подключаем код плагина, добавив в файл `app/client/javascripts/application.js.coffee` строку `#= require jquery.Jcrop.min`, а его стили, добавив в `app/client/stylesheets/application.css.sass` строку `@import jquery.Jcrop.min`.

```coffeescript
Nali.View.extend PhotoAvatar:

  insertTo: -> '.UserInterface'
  # вставляем в div.UserInterface

  onShow:  ->
    # при показе представления на странице
    photoBox  = @element.find '.photo'
    # находим контейнер для фотографии и определяем его размеры
    w = photoBox.width()
    h = photoBox.height()
    # вставляем фотографию и активируем на ней плагин jCrop
    @photo = @_( '<img src="' + @my.url( w, h ) + '" crossorigin="anonymous" />' ).appendTo( photoBox ).Jcrop
      aspectRatio: 1
      minSize:     [ 64, 64 ]
      onSelect:    ( coord ) => @onSelect coord

  onHide: ->
    # при скрытии удаляем фотографию и деактивируем jCrop
    @photo.data( 'Jcrop' ).destroy()
    @photo.remove()
    delete @coord

  onSelect: ( @coord ) ->
    # когда пользователь выделил область изображения
    # запоминаем координаты выделения

  crop: ->
    # вырезаем нужную область
    return @Notice.info 'Выделите область изображения для создания аватара' unless @coord
    # создаем холст с размерами 64*64
    canvas            = document.createElement 'canvas'
    canvas.width      = 64
    canvas.height     = 64
    context           = canvas.getContext '2d'
    context.drawImage @photo[0], @coord.x, @coord.y, @coord.w, @coord.h, 0, 0, 64, 64
    # отрисовываем на нем выделенный фрагмент и отправляем 
    # аватарку на сервер для дальнейшего сохранения
    @query 'photos.upload_avatar', image: canvas.toDataURL( 'image/jpeg' ), =>
      @hide()
      @Notice.info 'Аватар сохранен'
```
Все готово, аватарка сохраняется в облаке, осталось сделать её отображение. Откроем шаблон вида `UserInterface`, найдем блок 
```html
<!--кнопка на страницу user/index-->
<a class="button face" href="/user">
  <i class="faceicon-{ @gender }{ @image }"></i>
</a>
```
при наличии у пользователя аватара, он должен отображаться вместо иконки, поэтому тут логично создать хелпер, например
```html
<!--кнопка на страницу user/index-->
<a class="button face" href="/user">
  { +face }
</a>
```
который будет производить вставку нужного нам элемента. Вот только подобный код у нас присутствует в шаблоне вида `ContactIndex`,
```html
<span class="face">
  <i class="faceicon-{ @contact.gender }{ @contact.image }"></i>
</span>
```
где также потребуется аналогичный хелпер, поэтому чтобы не дублировать код, лучше возложить эту задачу на отдельный вид `UserFace` с простым шаблоном
```html
<span class="UserFace">{ +face }</span>
```
и кодом, состоящим из одного хелпера
```coffeescript
Nali.View.extend UserFace:

  helpers:
    face: ->
      # если есть аватар вставляем его, если нет вставляем картинку-образ
      if @getMy( 'avatar' )?
        '<span class="avatar" style="background-image: url(http://res.cloudinary.com/anonim-am/image/upload/' + @my.avatar + '.jpg)"></span>'
      else
        '<i class="faceicon-' + @getMy( 'gender' ) + @getMy( 'image' ) + '"></i>'
```
Теперь добавим инструкции отображения этого вида в шаблон вида `UserInterface`
```html
<a class="button face" href="/user">
  { face of @ }
</a>
```
и в шаблон вида `ContactIndex`
```html
<span class="face">
  { face of @contact }
</span>
```
Обновляем страничку - любуемся.

**Удаление аватара**

На данные момент наличие аватара "перекрывает" картинку образ. Чтобы снова перейти к отображению картинки-образа надо удалить аватар. Эту возможность мы реализуем на странице настроек образа. Добавим в шаблон вида `UserPerson` следующий код
```html
<p>Аватар</p>
<div class="avatar_info { @avatar? }">
  <!-- хелпер { @avatar? } с помощью css будет переключать видимость div блоков -->
  <div>
    <!-- если нет аватара будет предложение его создать -->
    <small>Выберите себе образ из представленных ниже, либо создайте свой уникальный аватар</small>
    <center>
      <a href="@@changeAvatar" class="accept">создать аватар</a>
    </center>
  </div>
  <div>
    <!-- если есть, то будут доступны кнопки удалить и изменить -->
    <small>На данный момент в качестве вашего образа используется аватар</small>
    <center>
      <a href="@@changeAvatar" class="accept">изменить</a>
      <a href="@@deleteAvatar" class="deny">удалить</a>
    </center>
  </div>
</div>
```
В клиентскую модель `User` добавим следующие методы
```coffeescript
  changeAvatar: ->
    @showPhotos().avatarModeOn().cancelIsClose = true
    # открываем галлерею для выбора фотографии для аватара,
    # параметр cancelIsClose будет менять поведение кнопки
    # "отменить", т.е. приводить к закрытию окна галлереи вместо 
    # отключения режима avatarMode

  deleteAvatar: ->
    @query 'users.delete_avatar'
    # для удаления аватара отправляем запрос в метод delete_avatar
    # серверного UsersController'a
```
В серверный `UsersController` добавим метод 
```ruby
  def delete_avatar
    @user.remove_avatar
    # удаляем аватар
    @user.sync
    # синхронизируем модель со всеми, следящими за ней, клиентами
  end
```
Все готово, все работает.

#### Отправка фотографий в диалог

Привязку фотографий к сообщению мы будем осуществлять через промежуточную модель `Messagephoto`, создадим её

	$ nali model Messagephoto
	$ bundle exec rake db:create_migration NAME=create_messagephotos

и сразу же настроим миграцию

```ruby
class CreateMessagephotos < ActiveRecord::Migration
  def change
    create_table :messagephotos do |t|
      t.belongs_to :message
      # принадлежит сообщению
      t.belongs_to :photo
      # принадлежит фотографии

      t.timestamps

      t.index :message_id
      t.index :photo_id
    end
  end
end
```
Мигрируем и настраиваем серверную модель

```ruby
class Messagephoto < ActiveRecord::Base

  include Nali::Model

  belongs_to :message, inverse_of: :messagephotos
  # сообщение
  belongs_to :photo,   inverse_of: :messagephotos
  # фотография
  has_one    :dialog,  through: :message
  # диалог

  validates :message_id, numericality: { only_integer: true }
  validates :photo_id,   numericality: { only_integer: true }

  def access_level( client )
    return :contact if user = client[ :user ] and self.dialog.users.include?( user )
    # возвращаем уровень доступа contact, если юзер, пытающийся получить доступ
    # находится в списке юзеров диалога
    :unknown
  end

end
```
Добавляем связи в модель `Message`
```ruby
  has_many   :messagephotos, inverse_of: :message, dependent: :destroy
```
и в модель `Photo`
```ruby
  has_many   :messagephotos, inverse_of: :photo, dependent: :destroy
  has_many   :dialogs,       through: :messagephotos
  has_many   :dialogs_users, through: :dialogs, source: :users
  
  # здесь помимо связей мы модифицируем метод access_level
  # добавив в него уровень contact
  def access_level( client )
    if user = client[ :user ]
      return :owner if self.user_id == user.id
      # возвращаем уровень owner, если юзер владелец фотографии
      return :contact if self.dialogs_users.include?( user )
      # возвращаем уровень contact, если юзер участник диалога,
      # в котором присутствует эта фотография
    end
    :unknown
  end
```

В серверном `MessagesController`'e модифицируем метод `create`, добавив возможность прицеплять фотографии к сообщению, если имеется массив их идентификаторов

```ruby
  def create
    ( @message = @dialog.messages.new( user: @user ) ).save validate: false
    # сначала создаем новое сообщение, здесь мы пропускаем валидации, т.к. 
    # иначе они не позволять сохранить его без атрибута text
    attach_photos
    # прикрепляем к нему фотографии если они есть
    if not @message.update( text: params[ :text ] ) and @message.messagephotos.count == 0
      # для перестраховки, если нет фотографий и нет атрибута text удаляем сообщение
      @message.destroy
    else
      # иначе синхронизируем его с участниками диалога
      sync_new_message
    end
  end

  private

    def attach_photos
      if params[ :photos_id ].is_a?( Array )
        params[ :photos_id ].each do |id|
          if photo = Photo.find_by_id( id ) and photo.user_id == @user.id
            @message.messagephotos.create photo: photo
            # создаем и сохраняем модели messagephoto, если фотографии
            # существуют и отправитель является их владельцем
          end
        end
      end
    end
```

**Настраиваем клиентскую часть**

Для отправки фотографий в диалог необходимо сначала их выделить (это мы уже реализовали), затем нажать кнопку "отправить". Отправка будет происходить в открытый диалог, поэтому на этот момент нам нужно знать открыт ли какой-либо диалог и, если открыт, то какой. Для этого немного модифицируем модель диалога

```coffeescript
Nali.Model.extend Dialog:

  beforeShow:
    index: ->
      # ...
      @Application.activeDialog = @
      # помещаем ссылку на этот диалог в объект Nali.Application

  afterHide:
    index: ->
      # ...
      @Application.activeDialog = null
      # обнуляем ссылку на активный диалог
```
Теперь в модели `User` реализуем метод 

```coffeescript
  sendSelectedPhotos: ->
    unless dialog = @Application.activeDialog
      return @Notice.info 'Откройте диалог с пользователем, которому хотите отправить фотографии'
    unless @selectedPhotos?.length
      return @Notice.info 'Выберите фотографии для отправки'
    if @selectedPhotos.length > 10
      return @Notice.info 'Можно отправлять не более 10-ти фотографий сразу'
    dialog.message.createMessage photosId: @selectedPhotos.pluck 'id'
    # создаем новое сообщение, передав в метод createMessage массив,
    # содержащий id отправляемых фотографий
    @hidePhotos()
    # закрываем галлерею
```
и немного модифицируем метод `createMessage` модели `Message`, добавив к передаваемым данным массив с id фотографий
```coffeescript
  createMessage: ( { photosId } ) ->
    # ...
    @query 'messages.create', dialog_id: @dialog_id, text: @text, photos_id: ( photosId or [] )
```

**Настраиваем синхронизацию**

Когда модель сообщения отправляется клиенту вместе с ней должны отправиться и фотографии к ней прикрепленные, для этого нужно добавить их в список синхронизируемых свойств сообщения

```yaml
Message:
  read:
    contact: [ dialog_id, user_id, text, messagephotos ] # сюда
```  
Кроме этого надо настроить синхронизируемые свойства модели `Messagephoto`
```yaml
Messagephoto:
  read:
    contact: [ message_id, photo ]
```
Синхронизация этой модели будет происходит с моделью фотографии, свойство `photo_id` "прицепится" автоматически. Для того чтобы разрешить участникам диалога получать фотографии, нужно добавить соответствующие права
```yaml
Photo:
  read:
    owner:   [ user_id, secret ]
    contact: [ +owner ]
```
Участники диалога будут иметь уровень доступа `contact` и получать теже свойства фотографий, что и их владельцы.

**Отображеиие прикрепленных фотографий**

Для начала надо надо определить место для их отображения, откроем шаблон вида `MessageIndex` и добавим в него еще один блок с инструкцией
```html
<div class="MessageIndex { @user.color }">
  <div class="name">{ =owner }:</div>
  <div class="text">
    { +text }
    <!-- вот тут будут отображаться наши прикрепленные фотографии -->
    <div class="photos">
      { preview of @messagephotos }
    </div>
  </div>
</div>
```
Настроим клиентскую модель `Messagephoto`
```coffeescript
Nali.Model.extend Messagephoto:

  belongsTo: [ 'message', 'photo' ]
  # принадлежит сообщению и фотографии
  # имеет атрибуты message_id и photo_id
  attributes:
    message_id:
      format:   'number'
    photo_id:
      format:   'number'

```

В клиентскую модель `Message` добавим связь с моделью `Messagephoto` и связь с моделью `Photo` через `Messagephoto`
```coffeescript
Nali.Model.extend Message:

  hasMany: [
    'messagephotos'
    photos: through: 'messagephotos'
  ]

  # ...
```
Прикрепленные фотографии будут отображаться в сообщении ввиде превьюшек, сложенных плитками в прямоугольник, вот так

![](./wiki/images/attach_photos.jpg)

Нажатие на превьюшку будет запускать слайдер (его мы уже создали), передавая ему список всех прикрепленных к сообщению фотографий, при этом стартовой будет та, на которую мы нажали.

Для превьюшек нужно создать новый вид 

	$ nali view MessagephotoPreview

шаблон у него будет такой же простой, как и у `PhotoPreview`

```html
<div class="preview"></div>
```
а код самого вида будет иным

```coffeescript
Nali.View.extend MessagephotoPreview:

  events: 'open on click'
  # при клике на представление запускаем метод open

  onShow: ->
    @preview ?= @element.find '.preview'

  open: ( event ) ->
    event.stopPropagation()
    @Application.user.showSlides @my.message.photos, @my.photo
    # открываем слайдер передавая ему список всех фотографий,
    # прикрепеенных к сообщению (@my.message.photos) и текущую
    # фотографию (@my.photo) в качестве стартовой

  resize: ( w, h ) ->
    # этот метод будет использоваться для формирования плитки
    # тут мы получаем размеры плитки в процентах, устанавливаем их
    # своем элементу и запрашиваем из облака фото предпросмотра
    # нужных размеров в px (их мы определяем с помощью width() и height())
    @element[0].style.width = w
    @preview[0].style.paddingTop = h
    @preview.css backgroundImage: 'url(' + @my.photo.url( @element.width(), @element.height(), false ) + ')'
```
Теперь нам нужно немного модифицировать метод `onShow` вида `MessageIndex` для формирования плиток предпросмотра

```coffeescript
  onShow: ->
    # ...
    @resizingPhotos()
    # рисуем прямоугольник с плитками предпросмотра
    @subscribeTo @my.messagephotos, 'update.length', @resizingPhotos
    # перерисовываем прямоугольник, если произошли изменения в наборе
    # прикрепленных фотографий, если этого не сделать то, если владелец удалит
    # фотографию она удалится отовсюду и в прямоугольнике появится "пробел"

  resizingPhotos: ->
    # здесь мы расчитываем размер каждой плитки так, чтобы
    # все вместе они вписались в прямоугольник
    if count = @my.messagephotos.length
      matrix     = []
      lines      = Math.round Math.sqrt count
      start      = Math.round count / lines
      first      = ( lines - 1 ) * start
      last       = count - first
      startWidth = 100 / start + '%'
      lastWidth  = 100 / last  + '%'
      height     = 60 / ( ( lines - 1 ) / start  + 1 / last ) + '%'
      # расчет производим в процентах, чтобы сетка была резиновой
      # и внезапный ресайз экрана не влиял на её внешний вид
      matrix.push startWidth for i in [ 0...first ]
      matrix.push lastWidth  for i in [ 0...last ]
      # заполняем матрицу размеров, затем согласно этой матрицы
      # устанавливаем размер каждой плитке
      messagephoto.viewPreview().resize matrix[ index ], height for messagephoto, index in @my.messagephotos
```
Финальным штрихом в файле `app/client/stylesheets/messagephoto/preview.css.sass` мы добавляем стили оформления нашим плиткам, запускаем браузер и проверяем сделанную работу.

#### Deployment

Разработка проекта завершена, все задачи реализованы, осталось загрузить его на сервер. Поскольку файловая система **Heroku** работает в режиме **read-only**, перед загрузкой нам нужно скомпилировать клиентскую часть приложения для работы в **production-окружении**, в этом нам поможет команда

	$ bundle exec rake client:compile RACK_ENV=production

Что она сделает:

* соберет файлы скриптов в один, сожмет и положит в `public/client/application.js`
* соберет файлы стилей в один, сожмет и положит в `public/client/application.css`
* соберет все шаблоны, и положит в `public/index.html`

В качестве базы данных **heroku** использует **PostgreSQL**, поэтому для работы с ней нам понадобится **gem pg**, добавим его в наш **Gemfile** в группу **production**, а **gem sqlite3** определим в группу **development**

```ruby
group :development, :test do
  gem 'sqlite3'
end

group :production do
  gem 'pg'
end
```
Кроме того, для запуска сервера в production-окружении в корне нужно создать файл с именем `Procfile` следующего содержания
```
web: bundle exec thin --max-conns 3000 --max-persistent-conns 1500 start -p $PORT
```

Далее мы делаем коммит, пушим наше приложение на сервер и запускаем миграции. После того, как таблицы будут созданы, наше приложение будет полностью готово к использованию.