#  You can test application at http://surls.pythonanywhere.com/

## API INFORMATION

1)Getting a short link from a long

Method : POST

Request URL :  http://surls.pythonanywhere.com/api/

Body : 

{
"url"	: 
{
  "long_url" : "https://exemple / ",
  "life_span" : 14 
}
}

long_url -  url thet you want to shorten

life_span - number of days the link will be active

The answer you get:

{
"url": [
  {
"long_url": ""https://exemple / ",
"short_url_key": "dP7dKo",
"reg_date": "2019-11-09T00:30:29.080366Z",
"life_span": 14
}
],
}

To go to the site use: http://surls.pythonanywhere.com/<short_url_key>

2)Getting information from short_url_key

Method : GET

Request URL : http://surls.pythonanywhere.com/api/<short_url_key>

The answer you get:

{
"url": [
  {
"long_url": ""https://exemple / ",
"short_url_key": "dP7dKo",
"reg_date": "2019-11-09T00:30:29.080366Z",
"life_span": 14
}
],
}

## LAUNCH INSTRUCTION 

Let's install using Linux as an example. Open bash console

### First, update the list of packages and install the necessary packages:
$ sudo apt update

$ sudo apt install software-properties-common

### Next, add the deadsnakes repository to the list of package sources:
$ sudo add-apt-repository ppa: deadsnakes / ppa

### Install Python 3.7 with the following command:
$ sudo apt install python3.7

### Clone repository 	
$ sudo apt install git 

$ git clone https://github.com/krivosheeverik/UrlsShortener

### Set virtual environment
$ sudo apt install python3-pip

$ pip3 install virtualenv virtualenvwrapper

$ mkvirtualenv myenv  

_The following steps must be completed with the virtual environment activated._

### Install Django
(myenv) ~ $ pip3 install Django==2.2.4 

### Install Django REST framework
(myenv) ~ $ pip3 install djangorestframework 

### Generate SECRET_KEY
Write to bash:

(myenv) ~ $ python3 

Now enter the python script

from django.utils.crypto import get_random_string

chars = 'abcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*(-_=+)'

get_random_string(50, chars) 

You got a key:

'0ok%3d+^i^cpg9%ne!ct$8go8sj%#wf2cdyq%4i=7*l3qyyi1x' 

Put your key in the variable SECRET_KEY in 'UrlsShortener\UrlsShortener\UrlsShortener\settings.py'

### Last settings 
Go to  'UrlsShortener\UrlsShortener\main\view.py'

change the variable DOMAIN_NAME to your website address, for example 'http://127.0.0.1:8000/'. 

Now open the console in 'UrlsShortener\UrlsShortener' and enter : 

python manage.py runserver  

You should get something similar:

Starting development server at http://127.0.0.1:8000/

Quit the server with CTRL-BREAK.

C:\GITHUB\UrlsShortener\UrlsShortener\main\views.py changed, reloading.

Watching for file changes with StatReloader


