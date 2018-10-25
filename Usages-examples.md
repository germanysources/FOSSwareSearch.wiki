## Some example usages ##

### Search through the readme file and projects written in the C++ language (filter directly on github) ###
```
python runMain.py [searchTerm] in:README.md language:C++
```
### Use sql queries ###
Display all Results:
```
sql>select * from Repositories order by score asc view block
```
List only repositories updated after 2018-04-01
```
sql>select * from Repositories where updated_at > date('2018-04-01') order by score asc view block
```
Get all found topics:
```
sql>select distinct topics from RepositoryTopics order by topic asc
```
Exclude repositories with the topic 'bot':
```
sql>select * from Repositories where not exists(select * from RepositoryTopics where html_url = Repositories.html_url and topic = 'bot') view block
```



