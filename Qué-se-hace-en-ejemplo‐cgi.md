# Librería CGI

Una de las formas más simples y directas para construir una aplicación Web desde cero en python, es usando el estándar
Common Gateway Interface (CGI), una técnica muy popular para escribir aplicaciones Web alrededor del año 1998.
Este tipo de enfoque no es necesariamente malo, más bien como es poco dinámico es fácil de comprender y entender, y también es sencillo de utilizar.

Sin embargo, para la creación de páginas web más especializadas puede presentar problemas como el duplicado, reducción de la productividad, código repetitivo o no modular. 

# Utilización de `cgi.FieldStorage()`

Actúa como una interfaz entre un servidor web y un script de Python, específicamente para manejar los envíos de formularios.

Decodifica los datos enviados a través de solicitudes GET o POST, incluidos campos de texto, cargas de archivos y otros elementos de formulario.

# `form.getvalue('name', 'Invitado')`

Lo que hace es que en caso de que la variable name no tenga valor, entonces utilizar la palabra Invitado. Mostrándola en el HTML.

# Imprimir el contenido HTML

```py
print(f"""
<html>
<head><title>Ejemplo CGI</title></head>
<body>
    <h1>¡Hola, {name}!</h1>
    <p>Este es un ejemplo básico de un script CGI en Python.</p>
    <form method="GET" action="hello.py">
        <label for="name">Escribe tu nombre: </label>
        <input type="text" id="name" name="name">
        <input type="submit" value="Enviar">
    </form>
</body>
</html>
""")
```



# Bibliografía:
cgi — Soporte de Interfaz de Entrada Común (CGI) — documentación de Python - 3.9.22. (s. f.). https://docs.python.org/es/3.9/library/cgi.html