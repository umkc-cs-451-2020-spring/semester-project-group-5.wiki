## Product Stack
Backend:
- Database: mysql (or sql server, I don't really care)
- Framework: Ruby on Rails

Frontend:
- Development server: Express (built on top of node.js)
- Framework: React

## Technologies
#### React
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
- 
#### Ruby
- [Interactive Tutorial](https://www.codecademy.com/learn/learn-ruby)
- [Ruby in Twenty Minutes](https://www.ruby-lang.org/en/documentation/quickstart/)
- [Ruby Core Documentation](https://ruby-doc.org/core-2.7.0/)
- [Understanding Ruby Blocks](https://mixandgo.com/learn/mastering-ruby-blocks-in-less-than-5-minutes)
##### installation
- https://stackify.com/install-ruby-on-windows-everything-you-need-to-get-going/ Windows installation (good fucking luck)

**Linux**  
```bash
curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-installer | bash
```
**Mac**  
If not already installed, download brew with this command
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Download and start mysql client
```bash
brew install mysql@5.7
brew services start mysql@5.7
```
Install a ruby version manager
```bash
brew install rbenv
rbenv init
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile #user ~/.zshrc if you are using zsh for your shell
source ~/.bash_profile
```
Install ruby
```bash
rbenv install 2.6.5
rbenv rehash
```


#### Session Management
- [Session Management in Rails](https://www.justinweiss.com/articles/how-rails-sessions-work/)
- [More Session Management](https://www.theodinproject.com/courses/ruby-on-rails/lessons/sessions-cookies-and-authentication)
- [User Authentication]()
TODO: Working in development environments