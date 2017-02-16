### System Requirements
* Web server with URL rewriting
* PHP 5.6.4 or newer

### How to Install SlimCMS

      git clone https://github.com/andrey900/SlimCMS.git
      cd SlimCMS
      php composer install
      php -S 127.0.0.1:8080 -t public/
      open browser url: http://127.0.0.1:8080

or

      mkdir ~/slimcms && cd ~/slimcms
      composer create-project -s dev andrey900/slimcms .
      php -S 127.0.0.1:8080 -t public/
      open browser url: http://127.0.0.1:8080

> After install create folder: **cache**, **log**. Set permittion from write you root folder for project.