# Training Exercise 2 Implementation

## 2.1 First step

??Based on your design implement the PLCS and verify that it works with a single car.??

<pre><code class="cpp">
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

pthread_mutex_t m;
pthread_cond_t enter, leave;
bool waitForPermissionEnter = false, 
waitForPermissionExit = false, 
carArrive = false, 
carExit = false;

void *carThread(void *arg)
{
    while (1)
    {
        pthread_mutex_lock(&m);
        carArrive = true;
        printf("Car waiting to enter.\n");
        pthread_cond_signal(&enter);

        while (waitForPermissionEnter == false)
        {
            pthread_cond_wait(&enter, &m);
        }
        printf("Car in parking lot\n");
        carArrive = false;
        pthread_cond_signal(&enter);

        sleep(5);

        printf("Car waiting to leave\n");
        carExit = true;
        pthread_cond_signal(&leave);

        while (waitForPermissionExit == false)
        {
            pthread_cond_wait(&leave, &m);
        }
        printf("Car left parking lot\n");
        carExit = false;
        pthread_cond_signal(&leave);

        pthread_mutex_unlock(&m);
        sleep(1);
    }
}

void *entryGuardThread(void *arg)
{
    while (1)
    {
        waitForPermissionEnter = false;
        pthread_mutex_lock(&m);

        while (carArrive == false)
        {
            pthread_cond_wait(&enter, &m);
            sleep(1);
        }
        sleep(1);
        printf("Enter Guard: car allowed to enter\n");
        sleep(1);
        waitForPermissionEnter = true;
        pthread_cond_signal(&enter);

        while (carArrive)
        {
            pthread_cond_wait(&enter, &m);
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
        printf("Exit Guard: car allowed to leave\n");
        sleep(1);
        waitForPermissionExit = true;
        pthread_cond_signal(&leave);
        
        
        while (carExit)
        {
            pthread_cond_wait(&leave, &m);
        }
        
        pthread_mutex_unlock(&m);
    }
}

int main()
{
    pthread_t car1, exitGuard, enterGuard;
    pthread_mutex_init(&m, NULL);

    pthread_create(&enterGuard, NULL, entryGuardThread, NULL);
    pthread_create(&exitGuard, NULL, exitGuardThread, NULL);
    pthread_create(&car1, NULL, carThread, NULL);

    pthread_join(enterGuard, NULL);
    pthread_join(exitGuard, NULL);
    pthread_join(car1, NULL);

    return 0;
}
</code></pre>

## 2.2 The grandiose test

??Extend the PLCS such that it can handle multiple cars.??
<pre><code class="cpp">
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>
#include <time.h>
#include <stdlib.h>

pthread_mutex_t m;
pthread_cond_t enter, leave;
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
        sleep(1);
    }
}

void *entryGuardThread(void *arg)
{
    while (1)
    {
        waitForPermissionEnter = false;
        pthread_mutex_lock(&m);

        while (carArrive == false)
        {
            pthread_cond_wait(&enter, &m);
            sleep(1);
        }
        sleep(1);
        printf("Enter Guard: car allowed to enter\n");
        sleep(1);
        waitForPermissionEnter = true;
        pthread_cond_signal(&enter);

        while (carArrive)
        {
            pthread_cond_wait(&enter, &m);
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
        printf("Exit Guard: car allowed to leave\n");
        sleep(1);
        waitForPermissionExit = true;
        pthread_cond_signal(&leave);

        while (carExit)
        {
            pthread_cond_wait(&leave, &m);
        }

        pthread_mutex_unlock(&m);
    }
}

int main()
{
    pthread_t car1, car2, car3, exitGuard, enterGuard;
    pthread_mutex_init(&m, NULL);

    int ID1 = 1;
    int ID2 = 2;
    int ID3 = 3;


    pthread_create(&enterGuard, NULL, entryGuardThread, NULL);
    pthread_create(&exitGuard, NULL, exitGuardThread, NULL);

    pthread_create(&car1, NULL, carThread, &ID1);
    pthread_create(&car2, NULL, carThread, &ID2);
    pthread_create(&car3, NULL, carThread, &ID3);

    pthread_join(enterGuard, NULL);
    pthread_join(exitGuard, NULL);
    pthread_join(car1, NULL);
    pthread_join(car2, NULL);
    pthread_join(car3, NULL);

    return 0;
}
</code></pre>

her kan vi se at bilerne, hvor end rodet det ser ud, alle kan komme ind og ud af p-pladsen:
<img width="277" alt="multipleCars" src="https://github.com/droggokid/Indlejret-Softwareudvikling/assets/73861467/1627388c-9dc2-4f41-9ce5-2b9739ef6493">

*Explain what pthread_cond_broadcast(cond) does and argue as to why you needed or didnt need it:*

broadcast unblocker alle de threads der venter på cond-signalet. Her ville den kunne være blevet brugt til at tillade alle biler der er i kø, at komme ind på eller ud af parkeringspladsen. I vores tilfælde testede vi kun med 3 biler, så vi følte ikke at vi havde brug for den. ift. opgavens logik giver det heller ikke nødvendigvis mening at flere biler kan køre ind på pladsen på samme tid. 