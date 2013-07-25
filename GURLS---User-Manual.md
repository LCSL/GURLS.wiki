=GURLS++ User Manual=

==GURLS++ Usage==
===GURLS++ Main Classes===
====The <code>GURLS</code> class ====
The <code>GURLS</code> class implements the GURLS Core. Its only method <code>run</code> runs the learning pipeline and is the main method the user would directly call. It accepts exaclty four arguments:
* The NxD input data matrix (N is the number of samples, D is the number of variables).
* The NxT labels vector (T is the number of outputs. For (multi-class) classification, labels +1 and -1 must be in the One-Vs-All format)..
* An options' structure.
* A job-id number.

Each time the data need to be changed (e.g. going from training process to testing process) <code>GURLS.run</code> needs to be invoked again.

====The <code>GurlsOptionsList</code> class ====

The options’ structure is built through the <code>GurlsOptionsList</code> class with default fields and values. The three main fields in the options’ structure are:
* <code>name</code>: identifies the file where results shall be saved.
* <code>seq</code>: specifies the (ordered) sequence of tasks, i.e. the pipeline, to be executed. Each task is defined by providing a task category and a choice amongst those available for that category, e.g. with "optimizer:rlsprimal" one sets the optimizer to be Regularized Least Squares in the primal space (see Section <a href='4-Available-methods#wiki-GURLS-2'>GURLS++ Available Methods<a> to know the available categories and choices for each categories).
* <code>process</code>: specifies what to do with each task. Possible instructions are:
** <code>ignore</code>
** <code>compute</code>
** <code>computeNsave</code>
** <code>load</code>
** <code>delete</code>

===Examples in GURLS++===

In the ’demo’ directory you will find GURLSloocvprimal.cpp. The meaning of the demo is the following:
* For the training data: calculate the regularization parameter minimizing classification accuracy via Leave-One-Out cross-validation and save the result, solve RLS for a linear classifier in the primal space and save the solution. Ignore the rest.
* For the test data set, load the used  (this is important if you want to save this value for further reference), load the classifier. Predict the output on the test-set and save it. Evaluate the average classification accuracy and as well as the precision-recall save them. In the following we report and comment the salient part of the demo.


First load the data from file. The training data is assumed to be stored in two .csv files, xtr_file and ytr_file, and the test data in two other .csv files, xte_file and yte_file:
 gMat2D<T> *Xtr, *Xte, *ytr, *yte;
 Xtr.readCSV(xtr_file);
 Xte.readCSV(xte_file);
 ytr.readCSV(ytr_file);
 yte.readCSV(yte_file);

then initialize an object of class GURLS and build an options’ list and by assigning it a name, in this case "Gurlslooprimal"
 GURLS G;
 GurlsOptionsList* opt = new GurlsOptionsList("Gurlslooprimal", true);

specify the task sequence
 OptTaskSequence *seq = new OptTaskSequence();
 *seq << "paramsel:loocvprimal" << "optimizer:rlsprimal"; << "pred:primal" << "perf:macroavg" << "perf:precrec";
 opt->addOpt("seq", seq);

initialize the process option
 GurlsOptionsList * process = new GurlsOptionsList("processes", false);

and define instructions for the training process
 OptProcess* process1 = new OptProcess();
 *process1 << GURLS::computeNsave << GURLS::computeNsave << GURLS::ignore << GURLS::ignore << GURLS::ignore;
 process->addOpt("one", process1);
 opt->addOpt("processes", process);

and testing process
 OptProcess* process2 = new OptProcess();
 *process2 << GURLS::load << GURLS::load << GURLS::computeNsave << GURLS::computeNsave << GURLS::computeNsave;
 process->addOpt("two", process2);

run gurls for training
 string jobId0("one");
 G.run(Xtr, ytr, *opt, jobId0);

run gurls for testing
 G.run(Xte, yte, *opt, jobId1);
 string jobId1("two");

====Further Examples====
The method <code>run</code> of class <code>GURLS</code> executes an ordered sequence of tasks, the pipeline, specified in the field seq of the options’ structure as
 {"<CATEGORY1>:<TASK1>";"<CATEGORY2>:<TASK2>";...}
These tasks can be combined in order to build different train-test pipelines. A list of the currently implemented GURLS tasks organized by category, is summarized in Table 1.
In order to run the other examples you just have to substitute the code fragment for the task pipeline
 *seq << ...

and for the sequence of instructions for the training process
 *process1 << ...

and testing process
 *process2 << ...

with the desired task pipeline and instructions sequence. In the following we report the fragment of code defining he task sequence and the training and testing instructions some popular learning pipelines.

====Linear classifier, primal case, hold-out cv====
tasks pipeline
 *seq << "split:ho" << "paramsel:hoprimal" << "optimizer:rlsprimal";
 *seq << "pred:primal" << "perf:macroavg";

instructions sequences 
 *process1 << GURLS::computeNsave << GURLS::computeNsave << GURLS::computeNsave;
 *process1 << GURLS::ignore << GURLS::ignore;
 *process2 << GURLS::load << GURLS::load << GURLS::load;
 *process2 << GURLS:: computeNsave << GURLS:: computeNsave;

====Linear classifier, primal case, hold-out cv====
tasks pipeline
 *seq <<"split:ho"<<"paramsel:siglamho"<<"kernel:rbf"<<"optimizer:rlsdual";
 *seq <<"pred:dual"<<"predkernel:traintest"<<"perf:macroavg";

instructions sequences 
 *process1 <<GURLS::computeNsave<<GURLS::computeNsave<<GURLS::computeNsave;
 *process1 <<GURLS::computeNsave<<GURLS::ignore<<GURLS::ignore<<GURLS::ignore;
 *process2 <<GURLS::load<<GURLS::load<<GURLS::load<<GURLS::load;
 *process2 <<GURLS:: computeNsave<<GURLS:: computeNsave<< GURLS:: computeNsave;

Here parameter selection for gaussian kernel requires selection of both the RLS regularization parameter and the kernel parameter, and is performed selecting the task <code>siglamho</code> for the category <code>paramsel</code>. Once the value for the kernel parameter is chosen, the gaussian kernel is built through the <code>kernel</code> task category with choice <code>rbf</code>.

===Customizing the Option Structure===

The options structure passed as third input to <code>GURLS.run</code> has a set of default fields and values. Some of these fields can be manually changed as in the following line of code
 opt.addOpt("<FIELD>", <VALUE>);

where <code><VALUE></code> belongs the correct class of options amongst:
* OptNumber
* OptString
* OptFunction

Below we list the most important fields that can be customized
* <code>nlambda (OptNumber 20)</code>: number of values for the regularization parameter
* <code>nsigma (OptNumber 25)</code>: number of values for the kernel parameter.
* <code>nholdouts (OptNumber 1)</code>: number of data splits to be used for hold-out CV.
* <code>hoproportion (OptNumber 0.2)</code>: proportion between training and validation set in parameter selection
* <code>hoperf (OptFunction "macroavg")</code>: objective function to be used for parameter selection.
* <code>epochs (OptNumber 4)</code>: number of passes over the training set for stocastic gradient descent. 
* <code>subsize (OptNumber 50)</code>: training set size used for parameter selection when using stocastic gradient descent.
* <code>singlelambda (OptFunction "mean")</code>: function for obtaining one value for the regularization parameter, given the parameter choice for each class in multiclass classification (for each output in multiple output regression).
