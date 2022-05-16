## ex00
Здесь нам надо отображать реальный адрес сокращённых ссылок, использую 3 команды bash: curl, grep, cut.  
Вводим команду `curl -s bit.ly/1O72s3U`:  

<img width="574" alt="ex00png1" src="https://user-images.githubusercontent.com/75737596/168579899-31fe8961-d7a4-4c8b-bcdf-e26e057ac985.png">. 

Нам нужна строчка содержащая `a href=`, для этого используем команду `grep "a href= "`. Для вырезания используем `cut -f2 -d '"'`.


