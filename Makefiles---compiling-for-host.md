#  Makefiles - compiling for host

## Training Exercise 2.1 Using makefiles - Next steps

Vi tilføjer variable,target 'all', 'clean' og 'help' til vores makefil:

<pre><code class="cmake">
CXX=g++
EXECUTABLE = hello
.PHONY: all
all: ${EXECUTABLE}

${EXECUTABLE}: hello.cpp
   ${CXX} -o ${EXECUTABLE} hello.cpp

clean:
   rm -f ${EXECUTABLE}

help:
   @echo "Available targets: hello, all, help, clean"

</code></pre>

## Training Exercise 2.2.1 Program based on multiple files.

Vi laver de simple cpp- og h-filer i samme mappe som vores Makefile: 

<pre><code class="cmake">
CXX=g++
EXECUTABLE = parts

.PHONY: all
all: ${EXECUTABLE}

${EXECUTABLE}: part1.o part2.o main.o
   ${CXX} -o ${EXECUTABLE} part1.o part2.o main.o

main.o: main.cpp
    ${CXX} -c main.cpp

part1.o: part1.cpp part1.h
    ${CXX} -c part1.cpp

part2.o: part2.cpp part2.h
    ${CXX} -c part2.cpp

clean:
   rm -f ${EXECUTABLE} *.o

help:
   @echo "Available targets: all, clean, help"
</code></pre>

Vi tester vores filer med følgende kommandoer:
<pre><code class="cmake">
stud@DeveloperVM:~/Desktop/ISU$ make help
stud@DeveloperVM:~/Desktop/ISU$ make all
stud@DeveloperVM:~/Desktop/ISU$ ./parts
stud@DeveloperVM:~/Desktop/ISU$ make clean
stud@DeveloperVM:~/Desktop/ISU$ ls
</code></pre>

## Training Exercise 2.2.2 Using pattern matching rules

Vi bruger patternmatching til at reducere vores makefil yderligere:
<pre><code class="cmake">
SOURCES = main.cpp part1.cpp part2.cpp
OBJECTS =${SOURCES:.cpp=.o}
CXX=g++
EXECUTABLE = parts

.PHONY: all
all: ${EXECUTABLE}

%.o: %.cpp
   ${CXX} -c -o $@ $^

${EXECUTABLE}: ${OBJECTS}
   ${CXX} -o $@ $^
clean:
   rm -f ${EXECUTABLE} *.o

help:
   @echo "Available targets: all, clean, help"
</code></pre>

I denne udgave af makefilen, er fordelen at vi slipper for at skrive de individuelle targets for alle filerne. Derimod bruger vi blot reglen "%.o: %.cpp" til alle vores targets.

##  Training Excercise 2.3 Problem

Vi bruger følgende Makefile til at køre koden: 
<pre><code class="cmake">
EXE=prog
OBJECTS=server.o data.o connection.o

$(EXE): $(OBJECTS)
   $(CXX) -o $@ $^
</code></pre>
*How are the source files compiled to object files, what happens?*
* .o filerne bliver skabt implicit ud fra source filerne. Den implicitte regel for c++ hedder:
‘$(CXX) $(CPPFLAGS) $(CXXFLAGS) -c’

*When would you expect make to recompile our executable prog - be specific / precise with respect to file names?*
* Make vil recompile prog.exe hvis selve exe filen eller .o filerne bliver slettet eller omdøbt, eller hvis nogen af .cpp filerne bliver ændret siden det sidste build.

*Make fails using this particular makefile in that not all dependencies are considered by the chosen approach. Which ones are not?*
* Der er ikke inkluderet nogle H-filer i SOURCES.

*Why is this dependency issue a serious problem?*
* Da H-filerne ikke er listed som dependencies, så vil ’prog’ ikke recompilere hvis der sker nogle ændringer i disse.

##  Training Exercise 2.4 Solution

Vi analyserer følgende kode:
<pre><code class="cmake">
SOURCES=main.cpp part1.cpp part2.cpp
OBJECTS=$(SOURCES :. cpp =.o)
DEPS=$(SOURCES :. cpp =.d)
EXE=prog
CXXFLAGS=-I.

$(EXE): $(DEPS) $(OBJECTS) # << Check the $(DEPS) new dependency
   $(CXX) $(CXXFLAGS ) -o $@ $(OBJECTS)

# Rule that describes how a .d (dependency) file is created from a .cpp
# file
# Similar to the assigment that you just completed %.cpp -> %.o
%.d: %. cpp
   $(CXX) -MT$@ -MM $(CXXFLAGS) $< > $@
   $(CXX) -MT$(@:.d=.o) -MM $(CXXFLAGS) $< >> $@

-include $(DEPS)
</code></pre>

Vi definer en variable SOURCES med vores source .cpp filer, en OBJECTS variable hvori tilsvarende objekt filer .o  laves fra source filerne, og en DEPS variable hvori tilsvarende dependency .d filer laves fra source filerne. Vi har derefter en EXE variable der indeholder navnet på den færdige .exe fil og en CXXFLAGS variable der indeholder compiler flag. På linje 7 defineres en target regel til oprettelse af prog.exe, hvor DEPS og OBJECTS defineres til dependencies. Linje 8 er opskriften for oprettelsen af prog.exe filen, der bruger C++ compileren med (CXX) og bruger flagene i CXXFLAGS, og linker objekterne til exe filen. 

Linje 12 bestemmer at for hver .cpp fil skal der være en tilsvarende .d fil. $(CXX) er igen vores C++ compiler, efterfulgt af -MT$@ der angiver target for dependecies, og $@ referer til target af denne regel altså den tilsvarende .d der laves ud fra .cpp filen. -MM fortæller compiler at lave dependency info i form af Makefile regler. $< er en automatisk variable der angiver det første prerequisite af reglen, hvilket er source filen, i dette tilfælde. > $@ omdirigerer outputtet og omskriver indholdet af .d filen med dependency reglerne.

Linje 14 genererer yderligere dependency info og appender til indholdet af .d filen. Linje 17 inkluderer dependency reglerne i DEPS i Makefile, da filerne indeholder info om dependency mellem source og header filerne, så vi sikrer at make genopbygger source filerne når header filer ændres. 