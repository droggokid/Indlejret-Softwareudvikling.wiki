# Improving code quality

## Training Exercise 4 Improving code quality...

Vi bruger den givne tilføjelse til makefilen:

### Training Exercise 4.1 clang-format

<pre><code class="cmake">
SOURCES = main.cpp part1.cpp part2.cpp
OBJECTS =${SOURCES:.cpp=.o}
DEPS =${SOURCES:.cpp=.d}
CLANG_FORMAT=/home/stud/.clang-format
CXX=g++
CXXFLAGS=-I.
EXECUTABLE = parts

.PHONY :all clean
all: ${EXECUTABLE}



${EXECUTABLE}:${DEPS} ${OBJECTS}
	${CXX} ${CXXFLAGS} -o $@  ${OBJECTS}  

%.d: %.cpp
	${CXX} -MT$@ -MM $(CXXFLAGS) $< > $@
	${CXX} -MT${@:.d=.o} -MM $(CXXFLAGS) $< >> $@

format: $(SOURCES:.cpp=.format)
%.format: %.cpp
	@echo "Formatting file '$<'"
	@clang-format -i $<
	@echo "" > $@

clean:
	rm -f ${EXECUTABLE} ${OBJECTS}

help:
	@echo "Available targets: parts clean help all"


#Fra terminal
stud@DeveloperVM:~/isu/lektion2/ovelse2-2$ make format
Formatting file 'main.cpp'
Formatting file 'part1.cpp'
Formatting file 'part2.cpp'


</pre></code>

Jeg anvender den på 'parts'-koden fra tidligere, og vi kan se at vi får dannet en .format-fil for part1-2 og main. Ydermere kan vi se at de regler der er specificeret i .clang-format bliver anvendt på koden, så den bliver simplificeret. Det ses bla ved part2.cpp der er blevet komprimeret til en linje:

<pre><code class="cpp">
#include "part2.h"
void part2() { std::cout << "This is part 2!" << std::endl; }
</code></pre>

## Training Exercise 4.2 clang-tidy

Vi tilføjer den givne kode til make-filen og kalder 'make tidy':

<pre><code class="cmake">
SOURCES = main.cpp part1.cpp part2.cpp
OBJECTS =${SOURCES:.cpp=.o}
DEPS =${SOURCES:.cpp=.d}
CLANG_FORMAT=/home/stud/.clang-format
CXX=g++
CXXFLAGS=-I.
EXECUTABLE = parts

.PHONY :all clean tidy format
all: ${EXECUTABLE}



${EXECUTABLE}:${DEPS} ${OBJECTS}
	${CXX} ${CXXFLAGS} -o $@  ${OBJECTS}  

%.d: %.cpp
	${CXX} -MT$@ -MM $(CXXFLAGS) $< > $@
	${CXX} -MT${@:.d=.o} -MM $(CXXFLAGS) $< >> $@

#format: $(SOURCES:.cpp=.format)
#%.format: %.cpp
#	@echo "Formatting file '$<'"
#	@clang-format -i $<
#	@echo "" > $@

tidy: $(SOURCES:.cpp =.tidy)
%.tidy: %.cpp
	@echo "Tidying file '$<'"...
	@clang-tidy $< -- $(CXXFLAGS)
	@echo "" > $@


clean:
	rm -f ${EXECUTABLE} ${OBJECTS}

help:
	@echo "Available targets: parts clean help all"

# fra terminal:
stud@DeveloperVM:~/isu/lektion2/ovelse2-2$ make tidy
make: Nothing to be done for 'tidy'.
</pre></code>

Her ser vi at der ikke umiddelbart sker det store. Teoretisk skulle vi have nogle advarsler eller påbud om ændringer i vores .tidy-filer, men der bliver ikke lavet nogle.



