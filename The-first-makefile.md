# h1. 1. The first makefile

## h2. 1.1 The ”Hello World” program

<pre><code class="cpp">
#include <iostream>

int main(){

std::cout << “Hello World!” << std::endl;

return 0;
}
</code></pre>


Dette giver output:
<pre><code class="console">
stud@DeveloperVM:~/isu/lektion2/test$ g++ -o hello hello.cpp
stud@DeveloperVM:~/isu/lektion2/test$ ./hello
Hello World!
</code></pre>

## h2. 1.2 Makefile basics

* *What is a target?*
Et target er det mål, som makefilen prøver at opnå. Det er altid en fil som der skal laves.

* *What is a dependant and how is it related to a target?*
Dependants eller pre-req er dem der står efter ´:´-kolonet efter et target, og det er de filer som target skal laves udfra.
 
* *Does it matter whether one uses tabs or spaces in a makefile?*
Ja, der skelnes mellem tab eller mellemrum. 
Alt efter et tab er commands der bestemmer hvad der skal gøres for at opnå ovenstående target.

* *How do you define and use a variable in a makefile?*
En variabel bliver et alias/reference til en tekst-streng som der typisk defineres i toppen af en makefile. 
Dermed kan mængden af tekst i makefilen forkortes og simplificeres.

* *Why use variables in a makefile?*
Hvis det er en længere makefile, kan processen blive enklere ved brug af variable i stedet for at skrive lange kommandoer.

* *How do you use a created makefile?*
Man kalder ´make´fra kommandolinjen, der også kan have parametre der specificerer targets for makefilen.
  
* *In the makefile scripting language they often refer to built-in variables such as these: – $&#64;, $< and $^ - explain what each of these represent.*
$&#64;: et alias for targetnavnet, så hvis target er ’hello.o’, vil $&#64; = hello.o.
$<: et alias for den første forudsætning, så hvis vi har target ’hello: hello.o hello_func.cpp’, så vil $< = hello.o

p((. *$(CC) and $(CXX):*


* *What do they refer to? How do they differ from each other?*
$(CC): er for Microsofts C-compiler og $(CXX) er c++-compileren.

p((. *$(CFLAGS) and $(CXXFLAGS):*


* *What do they refer to? How do they differ from each other?*
De er makefile macros eller variabler der indeholder compiler flags til C og C++ såsom optimerings niveauer og warning. For hhv. C og C++-compileren enables der switches.

* *What does $(SOURCES : .cpp = .o) mean? Any spaces in this text???*
Her betyder det at der kopieres alle filer fra SOURCES. De filer i SOURCES med ’.cpp’ som slut og erstattes med ’.o’-filer. De filer der ikke har .cpp i slutningen kopieres bliver ikke rørt ved.

## h2. 1.3 Writing the makefile

Med makefilen skrevet nedenfor
<pre><code class="c">
hello: hello.o
g++ -o hello hello.o

hello.o: hello.cpp
g++ -c hello.cpp
}
</code></pre>

Testes der i terminalen
<pre><code class="console">
stud@DeveloperVM:~/ISU$ nano Makefile
stud@DeveloperVM:~/ISU$ make hello
make: 'hello' is up to date.
stud@DeveloperVM:~/ISU$ ./hello
Hello Worlds!
</code></pre>