# **Naval's First Python programme**
### Splitting the words from an URL
### ### developed from REPL to list the words present a URL (non SSL/HTTP)

>>> from urllib.request import urlopen
>>> story = urlopen('http://sixty-north.com/c/t.txt')
>>> for line in story:
...     line_words = line.decode('utf8').split()
...     for word in line_words:
...         story_words.append(word)
...
>>>
>>> story.close()
>>> story_words
------------------------------------------------------------------------------------------------------------------

