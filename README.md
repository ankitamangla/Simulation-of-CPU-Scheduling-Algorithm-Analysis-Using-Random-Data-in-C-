//project cpu scheduling


#include<stdio.h>
#include<stdlib.h>
#include<time.h>
#include<conio.h>
#include<graphics.h>
#define n 5






//declaring global variables
typedef struct{
unsigned int id,bt,at,st,et,wt,pty,tat;
}process;

float fwt,swt,pwt,ftat,stat,ptat;
process p[n],s,c[n];

typedef struct{
	float twt,ttat;
}total;


/*
id  process id
bt  burst time
at  arrival time
st  start time
et  end time
wt  waiting time
pty  priority
tat  turnaround time
ttat total turnaround time
s  structure used for swapping
fcfs  first come first serve
sjf  shortest job first
twt  total waiting time
fwt  fcfs waiting time
swt  sjf waiting time
pwt  priority waiting time
*/





//initialising variables

void initial(){

int i;
srand(time(NULL));


for(i=0;i<n;i++)
	{
	p[i].id=i;
	p[i].bt=(rand()%5)+1;
	p[i].at=(rand()%10);
	p[i].pty=(rand()%10);
}


}








//calculating et,st,wt
total calculate()
{
	int i,j;
	total t;
	
	t.ttat=0;
	t.twt=0;

	for(i=0;i<n;i++)
	{
	if(i==0)
		{
		c[i].wt=0;
		c[i].st=c[i].at;
		c[i].et=c[i].st+c[i].bt;
		c[i].tat=c[i].wt+c[i].bt;
		}
	else
		{
		c[i].st=c[i-1].et;

			if(c[i].at>c[i].st)
				{
				c[i].st=c[i].at;
				c[i].wt=0;
				c[i].et=c[i].st+c[i].bt;
				c[i].tat=c[i].wt+c[i].bt;
				continue;
				}
	
		c[i].et=c[i].st+c[i].bt;
		c[i].wt=c[i].st-c[i].at;
		c[i].tat=c[i].wt+c[i].bt;
}}

for(i=0;i<n;i++)
{
t.twt=t.twt+c[i].wt;
t.ttat=t.ttat+c[i].tat;
}

t.twt=t.twt/(float)n;

t.ttat=t.ttat/(float)n;

return t;
}











//displaying gantt chart
void gantt()
{
int i,j,b[n];





gotoxy(6,wherey()+1);

printf("Gantt Chart\n");



//UPPER LINE
gotoxy(6,wherey()+0);
for(i=0;i<n;i++)
	{

	for(j=0;j<c[i].bt+2;j++)
		printf("_");
	printf("_");

}

printf("\n");
gotoxy(6,wherey()+0);
printf("|");



//printing process id
for(i=0;i<n;i++)
	{
	for(j=0;j<c[i].bt;j++)
		printf(" ");
	printf("p%d",c[i].id);
	
	printf("|");
}

printf("\n");
gotoxy(6,wherey()+0);
printf("|");


//printing bottom line
for(i=0;i<n;i++)
	{	 
	for(j=0;j<c[i].bt+2;j++)
		printf("_");

	printf("|");
}

printf("\n");

gotoxy(6,wherey()+0);

printf("%d",c[0].at);

//printing start time
for(i=0;i<n;i++)
	{
	for(j=0;j<c[i].bt+2;j++)
		printf(" ");
		
		if(c[i].tat>9)
		printf("\b\b\b");
	
	printf("%d",c[i].et);
}
}












//displaying the data
void output()
{
int i;


gotoxy(6,wherey()+0);
printf("ID\t\tAT\tBT\tPTY\tST\tET\tWT\tTAT");


gotoxy(6,wherey()+1);
for(i=0;i<70;i++)
printf("-");


for(i=0;i<n;i++)
	{

gotoxy(6,wherey()+1);
	printf("%u\t\t%u\t%u\t%u\t%u\t%u\t%u\t%u",c[i].id,c[i].at,c[i].bt,c[i].pty,c[i].st,c[i].et,c[i].wt,c[i].tat);
}



gotoxy(6,wherey()+1);
textcolor(3);
for(i=0;i<70;i++)
cprintf("-");

gantt();

gotoxy(6,wherey()+1);
textcolor(3);
for(i=0;i<70;i++)
cprintf("-");

 }









//for fcfs scheduling
void fcfs()
{
int i,j;
total w;

for(i=0;i<n;i++)
{
c[i]=p[i];
}

for(i=0;i<n-1;i++)
	{
	for(j=0;j<(n-1-i);j++)
		{
		if(c[j].at>c[j+1].at)
			{
			s=c[j];
			c[j]=c[j+1];
			c[j+1]=s;
	} 	}	}


w=calculate();

fwt=w.twt;
ftat=w.ttat;

output();


gotoxy(6,wherey()+1);
textcolor(7);
cprintf("Total waiting time = %f",fwt);
gotoxy(6,wherey()+1);
cprintf("Total turnaround time=%f",ftat);
}













//for sjf scheduling

void sjf(){
int i,j;
total w;

for(i=0;i<n;i++)
{
c[i]=p[i];
}

for(i=0;i<n-1;i++)
	{
	for(j=0;j<(n-1-i);j++)
		{
		if(c[j].at>c[j+1].at)
			{
			s=c[j];
			c[j]=c[j+1];
			c[j+1]=s;
	} 	}	}


for(i=0;i<n-1;i++)
	{
	for(j=0;j<n-i-1;j++)
		{
		if(c[j].bt>c[j+1].bt && c[j].at>=c[j+1].at)
			{
			s=c[j];
			c[j]=c[j+1];
			c[j+1]=s;
	} 	}	}


w=calculate();

swt=w.twt;
stat=w.ttat;
output();


gotoxy(6,wherey()+1);
textcolor(7);
cprintf("Total waiting time = %f",swt);
gotoxy(6,wherey()+1);
cprintf("Total turnaround time=%f",stat);

}













//for priority scheduling
void priority(){
		int i,j;
		total w;

for(i=0;i<n;i++)
{
c[i]=p[i];
}


for(i=0;i<n-1;i++)
	{
	for(j=0;j<(n-1-i);j++)
		{
		if(c[j].at>c[j+1].at)
			{
			s=c[j];
			c[j]=c[j+1];
			c[j+1]=s;
	} 	}	}


for(i=0;i<n-1;i++)
	{
	for(j=0;j<n-i-1;j++)
		{
		if(c[j].pty>c[j+1].pty && c[j].at>=c[j+1].at)
			{
			s=c[j];
			c[j]=c[j+1];
			c[j+1]=s;
	} 	}	}


	w=calculate();

pwt=w.twt;
ptat=w.ttat;
output();



gotoxy(6,wherey()+1);
textcolor(7);
cprintf("Total waiting time = %f",pwt);
gotoxy(6,wherey()+1);
cprintf("Total turnaround time=%f",ptat);
}









//ANALYSIS THE BEST SCHEDULING
void analysis()
{
	if(fwt<swt&&fwt<pwt)
	printf("fwt has lowest waiting time = %f",fwt);

	if(swt<fwt&&swt<pwt)
	printf("swt has lowest waiting time = %f",swt);

	if(pwt<fwt&&pwt<swt)
	printf("pwt has lowest waiting time = %f",pwt);

	if(pwt==fwt&&pwt==swt)
	printf("equal waiting time");
}















void graph (){

   float ratio, fr,sr,pr;
   int gd = DETECT, gm, x, y;
   initgraph(&gd, &gm, "C:\\TC\\BGI");
   ratio=360/(fwt+swt+pwt);
   fr=fwt*ratio;
   sr=swt*ratio;
   pr=pwt*ratio;
  // printf("\n%f\n%f\n%f",fr,sr,pr);
   settextstyle(BOLD_FONT,HORIZ_DIR,2);
   outtextxy(0,10,"Graphical Analysis using pie chart");
   /* Setting cordinate of center of circle */
   x = getmaxx()/2;
   y = getmaxy()/2;

   settextstyle(SANS_SERIF_FONT,HORIZ_DIR,1);
   setfillstyle(SOLID_FILL, RED);
   pieslice(x, y, 0,fr, 120);
   outtextxy(x + (fr/8), y - (fr/2), "FCFS");

   setfillstyle(SOLID_FILL, BLUE);
   pieslice(x, y, fr, (fr+sr), 120);
   outtextxy(x - (fr/2), y - ((fr+sr)/5), "SJF");

   setfillstyle(SOLID_FILL, GREEN);
   pieslice(x, y, (fr+sr), (pr+fr+sr), 120);
   outtextxy(x - ((fr+sr)/70), y+20, "PTY");




}
/*
//main controlling function
int main()
{

int c, m;
clrscr();

initial();
textbackground(2);
cprintf("\nPROJECT SIMULATION OF CPU SCHEDULING ALGORITHM \n\rANALYSIS USING RANDOM DATA\n\n\n\r");

textbackground(6);
cprintf("CPU scheduling is a process which allows one process to ");
cprintf("\n\ruse the CPU while the execution of another ");
cprintf("\n\rprocess is on hold (in waiting state) due to ");
cprintf("\n\runavailability of any resource like I/O etc, ");
cprintf("\n\rthereby making full use of CPU.The aim of CPU ");
cprintf("\n\rscheduling is to make the system efficient, fast and fair.\n\rWhenever the CPU becomes idle, the operating system must ");
cprintf("\n\rselect one of the processes in the ready queue to be executed. ");
cprintf("\n\n\rTypes of cpu scheduling :\n\n\r1. First Come First Serve (FCFS)");
cprintf("\n\r2. Shortest Job First (SJF)\n\r3. Priority Scheduling\n");

getch();




do{
clrscr();
textbackground(13);
cprintf("\n\rPlease press the number to choose from below options\n\r");
cprintf("\n\r1. FCFS Description with Gantt Chart");
cprintf("\n\r2. SJF Description with Gantt Chart");
cprintf("\n\r3. Priority Description with Gantt Chart");
cprintf("\n\r4. Analysis of cpu scheduling algorithms");
cprintf("\n\r5. Graphical Analysis of cpu scheduling algorithms\n\n");

scanf("%d",&m);
textbackground(0);
clrscr();
switch(m)
{
case 1:

printf("\nFirst Come First Serve\n");
printf("\nIn the First come first serve scheduling algorithm,");
printf("\nas the name suggests, the process which ");
printf("\narrives first, gets executed first, ");
printf("\nor we can say that the process which requests");
printf("\nthe CPU first, gets the CPU allocated first.\n\n");
fcfs();
output();
getch();
break;

case 2:

printf("\nShortest Job First\n");
printf("\nShortest Job First scheduling works on");
printf("\nthe process with the shortest");
printf("\nburst time or duration first\n\n");
sjf();
output();
getch();
break;

case 3:

printf("\nPriority\n");
printf("\nPriority is assigned for each process.");
printf("\nProcess with highest priority is executed");
printf("\nfirst and so on.Processes with same priority");
printf("\nare executed in FCFS manner.Priority can be");
printf("\ndecided based on memory requirements, ");
printf("\ntime requirements or any other resource requirement.\n\n");

priority();
output();
getch();
break;

case 4:

fcfs();
sjf();
priority();
clrscr();
printf("\n\n\nAnalysis of cpu scheduling algorithms\n\n");
analysis();
getch();
break;

case 5:

fcfs();
sjf();
priority();
graph();
getch();
break;


default:
printf("\nYou pressed the wrong button\n");
sleep(5);

};

clrscr();
textbackground(4);
cprintf("\n\rPress 1 to continue \n\r OR \n\rPress 0 to exit\n\r");
scanf("%d",&c);


}while(c==1);







return 0;
}*/
