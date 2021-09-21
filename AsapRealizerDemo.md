## Compiling and running the AsapRealizerDemo from (Asap) source
The AsapRealizerDemo illustrates how to set up a virtual human that is steered by AsapRealizer and contains several example BML scripts that can be executed through this virtual human.
Obtaining, resolving, compiling and running AsapRealizerDemo can be done as follows:

### Step 1: Obtain the sources and data
Clone the following repositories (see also GitRepositories):
 * AsapDemo
 * Asap
 * hmibuild
 * AsapResource

### Step 2: Resolve dependencies
`ant resolve`\\
`ant compilelist`

### Step 3: Set main class and run
`ant main`\\
`ant`
