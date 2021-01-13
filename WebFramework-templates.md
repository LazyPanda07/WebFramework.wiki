Template interpreter only works with code in `{% %}` wrapper in files with .wfdp extension.  
Each function call must be ended with semicolon.  
Each variable must be surrounded with '$' symbol.  

Example:  
...  
&lt;h1>{%print($name$, $surname$);%}&lt;/h1>  
...  

After interpreter run example would looks like  
...  
&lt;h1>UserName UserSurname&lt;/h1>  
...  


  