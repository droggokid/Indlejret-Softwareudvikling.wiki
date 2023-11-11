# Training Exercise 1 Design

??Design the PLCS using pseudo code or flowcharts.??

Herunder ses vores første design af PLCS i form af pseudokode. Vi definerer 3 forskellige threads, en der symboliserer en bil, en entry- og en exitguard. 

<pre><code class="cpp">
Mutex		m;
Condition	c;
spacesPL	#;

void CarThread()
{
	lock(m);
	waitAtEntryGate();
	carWaiting = true;
	condSignal(c);
	
	while (!whatWeAreWaitingFor){
		condWait(c,m);
	}
	
	enterPL;
	spacesPL--;
	carWaiting = false;
	condSignal(c);
	unlock(m);
	
	waitRandomTime();
	
	waitAtExitGate();
	lock(m);
	carWaiting = true;
	condSignal(c);
	
	while (!whatWeAreWaitingFor){
		condWait(c,m);
	}
	
	ExitPL;
	spacesPL++;
	carWaiting = false;
	condSignal(c);
	
	unlock(m);
}

void entryGuardThread()
{
	lock(m);
	
	while(!carWaiting){
		condWait(c,m);
	}
	
	openEntryGate();
	entryGateOpen = true;
	
	condSignal(c);
	while(carWaiting){
		condWait(c,m);
		
	closeEntryGate();
	entryGateOpen = false;
	
	unlock(m);
}

void exitGuardThread()
{
	lock(m);
	
	while(!carWaiting){
		condWait(c,m);
	}
	
	openExitGate();
	exitGateOpen = true;
	
	condSignal(c);
	while(carWaiting){
		condWait(c,m);
		
	closeEntryGate();
	entryGateOpen = false;
	
	unlock(m);
}
</code></pre>