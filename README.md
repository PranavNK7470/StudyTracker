<h1>This is the barebones template</h1><br>
<h2>steps to follow if you want to use it:</h2>
<p>1:activate the virtual env using the command ".venv/Scripts/activate" <br>
  2: run the command "pip install django" <br>
  3: run the command "cd StudyTracker"<br>
</p>
<h2>How to see the webpages</h2> <br>
<p>
  1: make sure you are in the StudyTracker/StudyTracker folder<br>
  2: run the command "py manage.py runserver"<br>
  3: copy the url given by django in the cmd and paste it in your browser<br>
</p>
<h2>If you are working on the database</h2><br>
<p>
  1: after you make the changes in the models.py file of the appropriate app, run the command "py manage.py makemigrations" and then "py manage.py migrate"<br>
</p>
<h2>If you are working on the frontent</h2><br>
<p>
  1: make sure you use the jinja interface for html and extend "website/index.html" in your project level html file , which should be stored in a template which should also
  contain a subfolder by the name of the app (the html file should be in the subfolder).
</p>
