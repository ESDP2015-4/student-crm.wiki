### Руководство разработчика для Ubuntu
 _Желательно все команды выполнять по отдельности._
 Для начала нужно установить поддержку языка ruby
### Установка Ruby

Поддержку на убунту можно установить несколькими способами, два из которых используя RVM и rbenv.
**Установка окружения на Ubuntu Linux c помощью RVM**

В консоли по очереди наберем следующие команды

`sudo apt-get install curl`

`sudo apt-get update`

`sudo apt-get install libgdbm-dev libncurses5-dev automake libtool bison libffi-dev`

`curl -L https://get.rvm.io | bash -s stable`

`source ~/.rvm/scripts/rvm`


**Установка самого языка Ruby**

Нужная нам версия это 2.1.5

`rvm install 2.1.5`


Укажем что наша версия должна быть по умолчанию

`rvm use 2.1.5 --default`

Проверим нашу версию

`ruby -v`

------------------------------------------------------------------------------------------------------

**Установка с помощью rbenv простой двухшаговый процесс: Сначала мы устанавливаем сам rbenv, а затем ruby-build:**

Перейдем в домашнюю директорию и наберем следущие команды в терминале:

`cd  `

`git clone git://github.com/sstephenson/rbenv.git .rbenv`

`echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc`

`echo 'eval "$(rbenv init -)"' >> ~/.bashrc`

`exec $SHELL`


**Следующие команды установят ruby-build:**

`git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build`

`echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc`

`exec $SHELL`

               

`git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash`


**Установим версию руби 2.1.5:**

`rbenv install 2.1.5`

Назначим версию 2.1.5 глобальной версией руби:

`rbenv global 2.1.5`

Убедимся в правильности установки:

`ruby -v`

-----------------------------------------------------------------------------------------------------
Далее укажем руби не устанавливать документации на гемы. Этого можно не делать, но сэкономит много времени:

`echo "gem: --no-ri --no-rdoc" > ~/.gemrc`

Установим гем bundler:

`gem install bundler`

### Установка и настройка Git:

Мы будем использовать Git для контроля версионности нашей системы, поэтому мы настроим его под наш Github аккаунт. Если у вас еще нет аккаунта, вы можете зарегистрироватся [здесь](https://github.com/). Это упростит работу в будущем.

**Установка Git:** 

`sudo apt-get update`

`sudo apt-get install git`

**Настройка Git:**

Замените YOUR NAME и YOUR@EMAIL.COM вашими данными:

`git config --global color.ui true`

`git config --global user.name "YOUR NAME"`

`git config --global user.email "YOUR@EMAIL.com"`


Далее сгенерируем ssh ключ. Наберем следующую команду и два раза нажмем enter:


`ssh-keygen -t rsa -C "YOUR@EMAIL.com"`


Далее скопируем результат следующей команды и вставим [сюда](https://github.com/settings/ssh):

`cat ~/.ssh/id_rsa.pub`

После этого, вы можете проверить работоспособность следующей командой:

`ssh -T git@github.com`

Вы должны увидеть что-то подобное:

Hi shamkeev! You've successfully authenticated, but GitHub does not provide shell access.

### Установка Rails

Так как Rails имеет много зависимостей, нам нужно будет уснововить runtime для Javascript как NodeJS. 
Для установки NodeJS, нам необходимо добавить PPA репозиторий:

`sudo add-apt-repository ppa:chris-lea/node.js`

Обновим список репозиторий убунту:

`sudo apt-get update`

И устанавливаем сам NodeJS:

`sudo apt-get install nodejs`

Так как rails является гемом, установим его как гем:

`gem install rails -v 4.2.4`

Т.к. мы используем rbenv, нам необходимо выполнить след. команду, чтобы исполняемый файл был доступен:

`rbenv rehash`

Теперь наберем следующую команду, чтобы убедиться что мы установили все верно:

`rails -v`

Если вы на выходе выводится вот такая строка: Rails 4.2.4, то вы успешно установили среду для разработки на Ruby On Rails!


### Клонирование репозитория

Если вы успешно настроили Git на вашей машине, то у вас не должно возникнуть проблем с клонированием репозитория. 
Для начала, перейдите в желаемую директорию, где будет лежать папка с файлами приложения, например в папку rails_projects:

`cd rails_projects`

Далее выполняем команду git clone:

`git clone git@github.com:ESDP2015-4/student-crm.git`

Далее перейдем в папку с приложением:

`cd student-crm`

Запустим команду для установки необходимых гемов и их зависимостей:

`bundle install`

Запустим миграции:

`rake db:migrate`

Запустим след. команду, чтобы заполнить базу тестовыми данными:

`rake db:seed`

И наконец запустим сервер:

`rails server`

Открываем браузер и переходим на страницу [localhost:3000](localhost:3000)




