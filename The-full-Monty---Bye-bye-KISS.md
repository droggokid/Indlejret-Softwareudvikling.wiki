# 3.2 The full Monty - Bye bye KISS

<pre><code class="cmake">

SOURCES=main.cpp part1.cpp part2.cpp
OBJECTS=$(addprefix $(OBJECT_DIR)/, $(SOURCES:.cpp=.o))
DEPS=$(addprefix $(OBJECT_DIR)/, $(SOURCES:.cpp=.d))
EXE=$(TARGET_DIR)/prog
CXXFLAGS=-I
ARCH?=x86-64

#Making for x86-64
# > make ARCH=x86-64
ifeq (${ARCH},x86-64)
CXX=g++
BUILD_DIR=build/x86-64
PROG_DIR=bin/x86-64
endif

#Making for architecture
# > make ARCH=arm
ifeq (${ARCH},arm)
CXX=arm-rpizw-g++
BUILD_DIR=build/arm
PROG_DIR=bin/arm
endif

#BUILD RULES
$(EXE): $(DEPS) $(OBJECTS) 
	$(CXX) $(CXXFLAGS) -o $@ $(OBJECTS)

$(OBJECT_DIR)/%.d: %.cpp
	@mkdir -p $(OBJECT_DIR)
	$(CXX) -MT$@ -MM $(CXXFLAGS) $< > $@
	$(CXX) -MT$(@:.d=.o) -MM $(CXXFLAGS) $< >> $@

ifneq ($(MAKECMDGOALS),clean)
-include $(DEPS)
endif

clean:
	rm -rf $(OBJECT_DIR) $(TARGET_DIR)

#Check build & target dir exist
$(shell mkdir -p $(OBJECT_DIR))
$(shell mkdir -p $(TARGET_DIR))
</code></pre>

*Objects placement - before*
Alle filer bliver gemt i samme directory, så man vil ikke kunne skelne imellem objekts og dependencies af forskellige arkitekturer, hvilket vil lede til problemer med compilation af programmet bl.a.
*Objects placement - after desired change e.g. new placement*
Efter ændringer i makefilen, vil objekt filerne blive placeret i undermapper ved ’BUILD_DIR’ baseret på architekturen. Afhængigt af arkitekturen vil objekterne enten blive placeret i undermappen ’build x84-64’ eller ’build arm’.
