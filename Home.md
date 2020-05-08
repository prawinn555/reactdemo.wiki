Welcome to the reactdemo wiki!

# Architecture

```flowchart
st=>start: Start:>http://www.google.com[blank]
e=>end:>http://www.google.com
op1=>operation: My Operation
sub1=>subroutine: My Subroutine
cond=>condition: Yes
or No?:>http://www.google.com
io=>inputoutput: catch something...
para=>parallel: parallel tasks

st->op1->cond
cond(yes)->io->e
cond(no)->para
para(path1, bottom)->sub1(right)->op1
para(path2, top)->op1
```




# Online live demo 🐇

Visit Live demo
* On Github page : https://prawinn555.github.io/reactdemo/
* On stackblitz : https://stackblitz.com/edit/dynamic-form5
* On codesandbox : https://codesandbox.io/s/github/prawinn555/reactdemo/tree/codeSandBox

# How to install & run 🏃‍♀️

see Readme
https://github.com/prawinn555/reactdemo


# Understand the code 🐇

See [[Code explanation]] 🤓