# Training Exercise 3 Extending PLCS now with a limit on the number of cars

??The entry guard must ensure that entry is not granted to a car if the parking lot is full.??

Vi har ændret vores multicar version til at kunne håndtere at der er en vilkårlig antal pladser i parkeringspladsen. Tanken bag vores tests var at hvis parkeringspladsen kunne håndtere at der er 3 biler begrænset til en plads, ville koden fungere for de fleste tilfælde. 

Vi har udarbejdet nogle forskellige versioner, hvor vi har oplevet forskellige resulater. I det version der kom tættest på at fungere som tænkt, oplevede vi at køen bliver overholdt i det første bil kommer ind i parkeringspladsen, og de to andre står i kø. I det den første bil får tiladelse til at forlade parkeringspladsen igennem exitGuard, vil i princippet alle biler der stå i kø komme ind på parkeringspladsen sammetidigt. 

I det version herunder, er dette ikke tilfældet. Som vist nederst på denne side, vil alle biler komme ind sammetidigt og der er kaos. Tanken med denne version var at udvide programmet til at kunne håndtere user input til at bestemme hvor mange biler og parkeringspladser der er. Vi kom derfor til at overskride timeboxen, vi havde besluttet os for, og bruge alt for meget tid på opgaven. 

<pre><code class="cpp">

#include <pthread.h>
#include <stdio.h>
#include <unistd.h>
#include <time.h>
#include <stdlib.h>

#define CAP 1

int cars = 3;
int freeSpaces = CAP;
pthread_mutex_t m;
pthread_cond_t enter, leave, spaces;
bool waitForPermissionEnter = false,
     waitForPermissionExit = false,
     carArrive = false,
     carExit = false;

void *carThread(void *arg)
{
    int *id = static_cast<int *>(arg);
    while (1)
    {
        pthread_mutex_lock(&m);
        carArrive = true;
        printf("Car %d waiting to enter.\n", *id);
        pthread_cond_signal(&enter);

        while (waitForPermissionEnter == false)
        {
            pthread_cond_wait(&enter, &m);
        }
        printf("Car %d in parking lot\n", *id);
        carArrive = false;
        pthread_cond_signal(&enter);

        srand(time(0));
        int time = rand() % (1 - 10 + 1) + 10; // tilfældigt helt tal mellem [a;b]

        pthread_mutex_unlock(&m);
        sleep(time);
        pthread_mutex_lock(&m);

        printf("Car %d waiting to leave\n", *id);
        carExit = true;
        pthread_cond_signal(&leave);

        while (waitForPermissionExit == false)
        {
            pthread_cond_wait(&leave, &m);
        }
        printf("Car %d left parking lot\n", *id);
        carExit = false;
        pthread_cond_signal(&leave);

        pthread_mutex_unlock(&m);
        sleep(time);
    }
}

void *entryGuardThread(void *arg)
{
    while (1)
    {
        waitForPermissionEnter = false;
        pthread_mutex_lock(&m);
        if (freeSpaces > 0)
        {
            while (carArrive == false)
            {
                pthread_cond_wait(&enter, &m);
                sleep(1);
            }
            freeSpaces--;
            printf("Enter Guard: Car allowed to enter. Free Spaces: %d\n", freeSpaces);
            waitForPermissionEnter = true;
            pthread_cond_signal(&enter);
            sleep(1);

            while (carArrive)
            {
                pthread_cond_wait(&enter, &m);
            }

            waitForPermissionEnter = false;
            pthread_cond_signal(&enter);
        }
        else
        {
            printf("Parking lot full\n");
            while (freeSpaces == 0)
            {
                pthread_cond_wait(&spaces, &m);
            }
        }

        pthread_mutex_unlock(&m);
    }
}

void *exitGuardThread(void *arg)
{
    while (1)
    {
        waitForPermissionExit = false;
        pthread_mutex_lock(&m);

        while (carExit == false)
        {
            pthread_cond_wait(&leave, &m);
            sleep(1);
        }
        sleep(1);
        printf("Exit Guard: car allowed to leave. Free Spaces: %d\n", freeSpaces);
        sleep(1);
        waitForPermissionExit = true;
        pthread_cond_signal(&leave);
        freeSpaces++;
        pthread_cond_signal(&spaces);

        while (carExit)
        {
            pthread_cond_wait(&leave, &m);
        }

        pthread_mutex_unlock(&m);
    }
}

int main()
{
    pthread_t exitGuard, enterGuard;
    pthread_t carArray[cars];
    int carIDs[cars];

    pthread_mutex_init(&m, NULL);

    pthread_create(&enterGuard, NULL, entryGuardThread, NULL);
    pthread_create(&exitGuard, NULL, exitGuardThread, NULL);

    for (int i = 0; i < cars; i++)
    {
        carIDs[i] = i + 1;
        pthread_create(&carArray[i], NULL, carThread, &carIDs[i]);
    }

    pthread_join(enterGuard, NULL);
    pthread_join(exitGuard, NULL);

    for (int i = 0; i < cars; i++)
    {
        pthread_join(carArray[i], NULL);
    }

    return 0;
}

</code></pre>

Terminal:
![capped](https://github.com/droggokid/Indlejret-Softwareudvikling/assets/73861467/7958eb83-62f3-4765-94b3-f3b2a64a2f26)

