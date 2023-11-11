# Libraries

Vi downloader ncurse-librariet "libncurse5-dev" og tilføjer parameteren '-lncurses' til vores make

<pre><code class="cmake">
# MAKEFILE
SOURCES = main.cpp
OBJECTS = ${SOURCES:.cpp=.o}
CXX = gcc
EXECUTABLE = hello

.PHONY: all clean help

all: $(EXECUTABLE)

%.o: %.cpp
	${CXX} -c -o $@ $^

$(EXECUTABLE): ${OBJECTS}
	$(CXX) -o $@ $^ -lncurses

clean:
	rm -f $(EXECUTABLE) $(OBJECTS)

help:
	@echo "Available targets: all, clean, help"

</pre></code>

Som vist på linket, skriver vi følgende hello.cpp-fil:


<pre><code class="cpp">
#include <ncurses.h>
int main()
{	
	initscr();			/* Start curses mode 		  */
	printw("Hello World !!!");	/* Print Hello World		  */
	refresh();			/* Print it on to the real screen */
	getch();			/* Wait for user input */
	endwin();			/* End curses mode		  */

	return 0;
}
</pre></code>

Når filen kompileres og køres ser vi hvordan at der bliver åbnet et grafisk "vindue", hvor vi ser "hello World!!!" - fremfor at vi bare ser det printet til terminalen.