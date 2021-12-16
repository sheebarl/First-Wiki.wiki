In Intellij click File-->new Project-->Spring Intializer.Type name and group:se.jensen.caw21 .Then project SDK select openjdk 17.select Java- 17.
Then click next and click finish.In pom.xml add dependency and load maven as well.In java class add some import and annotation.write some methods and run the project.
Then in browser type localhost:8080 or 127.0.0.1:8080.It displays the output in browser.Try again with other methods localhost:8080/undersida  or 127.0.0.1:8080/undersida or 127.0.0.1:8080/finnsej.It displays another output of that method.

Open your terminal (Ubuntu, git-bash or Terminal on OSX) and test using the program curl. You may need to run apt install curlin Ubuntu or homebrew install curlOSX).

Remember that the dollar sign is only an indicator that what is written after it is something you can write in the terminal. If it says so $ curl -s 127.0.0.1:8080, you only need to write curl -s 127.0.0.1:8080- that is, without the dollar sign.
Then in gitbash type curl -s localhost:8080 or curl -s 127.0.0.1:8080.Here also it displays the output.
curl -s localhost:8080/undersida or curl -s 127.0.0.1:8080/undersida or curl -s 127.0.0.1:8080/finnsej.


What we see in our examples above is the content of the page. What we are most often interested in. It's kind of like the actual message in an email. But with email, we also have other information, such as when it was sent or from whom. Similar information exists for HTTP, and this is called "headers" and is metadata - that is, data about our data.

If we use curl with -I, we will see header information.
try curl -I -s localhost:8080 or curl -I -s 127.0.0.1:8080.Here also it displays the output.
curl -I -s localhost:8080/undersida or curl -I -s 127.0.0.1:8080/undersida.
curl -I -s 127.0.0.1:8080/finnsej

