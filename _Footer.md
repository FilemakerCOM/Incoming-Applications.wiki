<footer>
  <nav id="wiki-index">
    <ul>
      <li><b><a href="/FilemakerCOM/Incoming-Applications/wiki">Home</a></b></li>
      <li><a href="#tables">Tables</a></li>
      <li><a href="#fields">Fields</a></li>
      <li><a href="#layouts">Layouts</a></li>
      <li><a href="#next-steps">Next Steps</a></li>
    </ul>
  </nav>
</footer>

\```python echo=False
x = 0
\```

# You are really <% print("really" if x > 0.50 else "")%> smart


\```python results='raw', echo=False
if x < 0.50:
  print (
  """
-  bullet point number 1
-  bullet point number 2
-  bullet point number 3
  """)
else:
  print (
  """
-  bullet point 9
-  bullet point 8
-  bullet point 7
  """)
\```
