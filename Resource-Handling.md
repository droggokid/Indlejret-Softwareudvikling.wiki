# Exercise 7 - Resource Handling

## T1 - SmartString

<pre><code class="cpp">
//header

#include <string>

class SmartString
{
public:
    SmartString(std::string *str);
    ~SmartString();
    std::string *get();
    std::string *operator->();
    std::string &operator*();

private:
    SmartString(const SmartString &other);
    SmartString &operator=(const SmartString &other);
    std::string *str_;
};

//CPP

#include "SmartString.h"

SmartString::SmartString(std::string *str)
    : str_(str)
{
}

SmartString::~SmartString()
{
    delete str_;
}

std::string *SmartString::get()
{
    return str_;
}

SmartString::SmartString(const SmartString &other)
{
}

SmartString &SmartString::operator=(const SmartString &other)
{
}

std::string *SmartString::operator->()
{
    return str_;
}

std::string &SmartString::operator*()
{
    return *str_;
}


</code></pre>

Questions to answer:

• *Why must the copy constructor and assignment operator be private with no implementation? and what is the consequence when these are private?*


Når vi vælger ikke at implementere vores ctor og assignmentoperator, vil compileren lave dens egen, hvilket i denne tilfælde kunne være problematisk. Copy constructoren og assignment operatoren, compileren genererer vil arbejde med værdien af pointeren og ikke objektet det peger på.
Med de default genererede funktioner, i tilfælde af hvis to SmartString objekter bliver kopiret, vil de pege på det samme std::string objekt, som kan lede til double deletion. 
Vi vælger derfor at deklarere dem uden en implementation for at sikre at de ikke kan tilgåes uden for klassen. De erklæres derudover som private for at forhindre brugere fra at lave kopier af SmartString objekter ved uheld.

• *What exactly does the operator->() do?*

Bruges til at overloade -> operatoren, som bruges til at tilgå en member af en ojekt som peges på af en pointer.


