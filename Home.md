Welcome to the HMM wiki!

This project contains a couple of experiments with a Hidden Markov Model, a statistical model in which to predict the (hidden) state of a finite state machine based upon a series observations. HMM is a Dynamic Baysian Network and is computed by using the Viterbi algorithm.

The project demonstrates a simple example of its use based upon the diary of Jacob Eisner and the number of icecreams he ate at a certain day.

When used you should prob properly implement a main.cpp but as a quick reference consider the following example:

	//number of pages in Jacob Eisners Dairy.
	const int NPAGES = 3;

	//description of states
	const int NSTATES = 2;

	int *States = new int[NSTATES];
	States[0] = WARM; States[1] = COLD;

	//description of observations
	const int NOBS = 3;
	int *Obs = new int[NOBS];
	Obs[0]=ONE;	Obs[1]=TWO;	Obs[2]=THREE;

	//init Transition & Emmision Matrix
	Matrix<double> Transition(2,2);			//2 cols, 2 rows
	Matrix<double> Emmision(3,2);			//3 cols, 2 rows

	//init Transition, Emmision & Init (A,B,p) data arrays
	double *transition 	= new double[NSTATES*NSTATES];	//fill data for Transition
	double *emmision 	= new double[NSTATES*NOBS];		//fill data for Emmision
	double *init 		= new double[NSTATES];

	//set transition data probabilities
	transition[0] = WtoW; transition[2] = WtoC;
	transition[1] = CtoW; transition[3] = CtoC;

	//set emmision data probabilities
	emmision[0] = WONE; emmision[2] = WTWO; emmision[4] = WTHREE;
	emmision[1] = CONE; emmision[3] = CTWO; emmision[5] = CTHREE;

	//set init values 
	init[0] = INITW; init[1] = INITC;

	//fill Transition & Emmision matrices with appropriate probabilities.
	Transition.fillMatrix(transition, 4);
	Emmision.fillMatrix(emmision, 6);
	
	//define HMM Model.
	HMM<double> hmm(States,NSTATES,Obs,NOBS,Transition,Emmision,init);	
	hmm.print();
	
	int *page = new int[NPAGES];
	page[0]=THREE; page[1]=ONE; page[2]=THREE;
	
	double obsprob = hmm.observationProbabilitiy(page,3);
	
	cout << endl << "Probability for Observation Sequence: 3,1,3: " << obsprob << endl;
	
	return 0;



