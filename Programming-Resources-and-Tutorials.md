## Product Stack
Backend:
- Database: mysql (or sql server, I don't really care)
- Framework: Ruby on Rails

Frontend:
- Development server: Express (built on top of node.js)
- Framework: React  

Essentially, react will handle serving up the webpage to the user. User data, notifications, session cookies, etc. will be fetched from the API via AJAX and then react will create the UI around it.  

[This tutorial](https://medium.com/@pamit/todo-list-building-a-react-app-with-rails-api-7a3027907665) is actually pretty close to what we will be doing, so take a look at it as an example
## Installation Instructions
#### Windows
I will note, that it _is_ possible to install ruby and rails on windows. However, it is still recommended that you develop ruby on either Mac or Linux. Some ruby libraries may still have not been brought up-to-date for development on windows.
- https://stackify.com/install-ruby-on-windows-everything-you-need-to-get-going/ Windows installation (good luck)

### Pre-requisites 
Since rails needs to access a database, we need to install the mysql client onto our machines for it to hit
#### Linux
```bash
sudo apt-get update
sudo apt-get install mysql-server
```

Start the Server
```bash
sudo systemctl start mysql
```
#### Mac  
If not already installed, download brew with this command
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Install and start the service
```bash
brew install mysql@5.7
brew services start mysql@5.7
```

Restart server on boot up
```bash
sudo systemctl enable mysql
```

### Ruby
While there are a few ways to install ruby, the easiest way is to use a version manager. We will use the rbenv tool for our install.

#### Linux
Install rbenv
```bash
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-installer | bash
```
#### Mac
```bash
brew install rbenv
```
#### Both
Initialize rbenv and make sure it loads on start up
```bash
rbenv init
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile #use ~/.zshrc if you are using zsh for your shell instead of bash
source ~/.bash_profile
```

Install ruby
```bash
rbenv install 2.6.5
rbenv rehash
```

### Rails
```bash
gem install bundler
gem install rails
```
## Resources
#### API
- [How to design APIs](https://www.youtube.com/watch?v=_YlYuNMTCc8&feature=youtu.be)
- [Official Documentation for Creating Rails APIs](https://guides.rubyonrails.org/api_app.html)
#### React
- [React Docs](https://reactjs.org/docs/getting-started.html)
- [Tutorial](https://reactjs.org/tutorial/tutorial.html)
- [AJAX in react](https://reactjs.org/docs/faq-ajax.html) (we will be using the axios package)
- [Bootstrap in React](https://react-bootstrap.github.io/getting-started/introduction/)
#### HTML
- [Basic HTML Tutorial](https://www.w3schools.com/html/default.asp)  
- [HTML 5 Introduction](https://www.w3schools.com/html/html5_intro.asp)
#### CSS
- [Basic Tutorial](https://www.w3schools.com/css/default.asp)  
#### JavaScript
- [Bare Minimums](https://www.w3schools.com/js/default.asp)  
- [JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript)  
#### Bootstrap (CSS framework)
- [Basics](https://www.w3schools.com/bootstrap4/default.asp) 
- [Official Reference](https://getbootstrap.com/docs/4.4/getting-started/introduction/)
#### AJAX
- [AJAX Overview](https://www.w3schools.com/js/js_ajax_intro.asp)
#### HTTP
- [HTTP Tutorial](https://www.tutorialspoint.com/http/index.htm)
#### Cookies
- [MDN Reference for Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
#### Rails
- [Official Rails Documentation](https://guides.rubyonrails.org/index.html)
- [An Introduction to Rails](https://guides.rubyonrails.org/getting_started.html)
- [Fairly extensive ruby introduction](https://www.learnenough.com/ruby-on-rails-4th-edition-tutorial/beginning)
- [Intermediate Tutorial](https://www.freecodecamp.org/news/lets-create-an-intermediate-level-ruby-on-rails-application-d7c6e997c63f/)
#### Ruby
- [Interactive Tutorial](https://www.codecademy.com/learn/learn-ruby)
- [Ruby in Twenty Minutes](https://www.ruby-lang.org/en/documentation/quickstart/)
- [Ruby Core Documentation](https://ruby-doc.org/core-2.7.0/)
- [Understanding Ruby Blocks](https://mixandgo.com/learn/mastering-ruby-blocks-in-less-than-5-minutes)
#### Session Management
- [Session Management in Rails](https://www.justinweiss.com/articles/how-rails-sessions-work/)
- [More Session Management](https://www.theodinproject.com/courses/ruby-on-rails/lessons/sessions-cookies-and-authentication)
- [User Authentication]()
##### installation
TODO: Working in development environments