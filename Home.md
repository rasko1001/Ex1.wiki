לק"י
Welcome to the Ex1 wiki!

 
Ex1- a brief explenation about ecxrsize Ex1 that use polynom (that in his tutrn use a monom) to implement a comlplex funcion that's use two function/ copmlexfunction and some aritmetic func between them.  
 
  A monomial is an expression that represent a y=f(x) when the coefficient of x can be any real number and the power can be any normal number. https://en.wikipedia.org/wiki/Monomial 
 
 A polynomial is an expression that represent a number of monomial with a different power. F(x)= ∑monomial. 
https://en.wikipedia.org/wiki/Polynomial  We got a class of Monom that was almost complete a had to add write the fooling fun: 

#  **Monom** 
              1) public Monom(String s) {;} 
A contractor of Monom that get a String as input and initialize a Monom that represent the String as "-3x^5" = -3x^5 . 
 2)public void add(Monom m) {;} 
              A func that get Monom (with the same power) and add the coef of him to the one                  w           who we want's to get add's 
 3)public void multiply (Monom d) {;} 
              A func that get Monom and multiply  him by multiply  the coef and add the power of                                                                                      w           two monom. 
 4)public String toString() {;} 
               A Func that take a object of monom and give him a String representing. 
In func 1&4 I had to notices that "x" mean that the coef is 1 and the reverse, and so on.   
After I had those funcs I prosed to build the polynom class. 
 
 
 
 
 
 
 # **Polynom**
  The polynom get represent by a Arraylist of Monom. So most of the time all I had to do was to implement the method of the monom for each monom in the arraylist, and I in did use a lot of time "for each".  The func I had to add/implement was: 
1)public Polynom() {;} 
A contractor that initialize a new array list of monom. 
  
               2)public Polynom(String s) {;} 
A contractor that initialize a new array list of monom, and get a string that’s represent a polynom, I split all the string by "+" (before that I replace all "-" with "+") and then use a "for each" to send every string that now represent a monom to the constractor of monom (string), and add every monom to the array. 
 
  
3)public double f(double x) {;} 
A func to run on "for each" monom in the polynom and get for each monom the answer of the f(x) for a giving x' the add all the answers and that’s the answer I had send. 
 
4)public void add(Polynom_able p1) {;} 
A func that’s get a polynom and add it to our's polynom by using an iterator and send every  monom in p1 to the polynom with func 5). 
 
5)public void add(Monom m1) {;} 
A func that’s get a monom and add it to a polynom by checking if there is an monom in  the polynom with the same power, if there is it will add the coef, if there isn’t it will add a new monom to the polynom. 
 
6)public void substract(Polynom_able p1) {;} 
A func that’s get a polynom and substract it to from our polynom by multiply p1 with the monom -1, and then add it to the polynom with func 4). 
 
 
 
7)public void multiply(Polynom_able p1) {;} 
A func that’s get a polynom and multiply it with our polynom by multiply every monom in p1 with every monom with our, for that I use a new polynom to keep all the results before I change the polynom' and only then I switch between the new one and our. 
 
8)public boolean equals(Polynom_able p1) {;} 
Using a method that I added toString I check if both of the polynom are equals by use the compre func.  
 
9)public boolean isZero() {;} 
if the polynom had no monom in it or the only monom is the Zeromonom return true, else return flase. 
 
10)public double root(double x0, double x1, double eps) {;} 
assuming that f(x) get 0 in the some point between x1 to x2 return that’s x by checking every x between the to point in progress of eps in each check. If f(x)<eps return x. 
 
11)public Polynom_able copy() {;} 
Making a deep copy of the polynom by give him a String representing and then use the constructor(String) func 2) to make exactly the same polynom.   
 
12)public Polynom_able derivative() {;} 
Using the derivative of monom  I run all the monom in "for each" to derivative every monom in the polynom. 
 
13) public double area(double x0, double x1, double eps) {;} 
Using "integral by raiman"  I run every f(x) between x0 to x1 and multiply the answer with eps, then return the combined answer.   
 
14)public Iterator<Monom> iteretor() {;} 
Just use the iterator of java in arraylist. 
15)public void multiply(Monom m1) {;} 
Multiply every monom on our polynom with a given monom. 

As I said I add also the func: 
16) public String toString() {;} 
That make's a string representation of a polynom after(!) sorting him from the smallest power to the greatest one.  Then for each monom get a it toString and add it to the string that represent the polynom. 


# **complexFunction** 

 **ComplexFunction implements interface complex_function extends function**
	
  **1)** public ComplexFunction () - a contructor that intielaze a blank comlexfunction
  
  **2)** public ComplexFunction (Operation op, function f1, function f2) - a consturcor that get 2 finc and opretion and 
     intialze a copmlexfunction from them.
  
  **3)** public ComplexFunction (function f1) - a constructor that get only one fun and intilaze it with only left func and diffult opertion.   
  
  **4)** public ComplexFunction(String oper,function f1,function f2) - a constructor that get String of oprtion and two funcs, 
     build a copmlexfunction with that's. 
 
  **5)** public void plus(function f1) - a func that's will add the result of two func/cf, after giving a double to the 
     cf. 
  
  **6)** public void mul(function f1)- a func that's will multiplie  the result of two func/cf, after giving a double to the 
     cf. 
  
  **7)** public void div(function f1) - a func that's will divide the result of two func/cf, after giving a double to the 
     cf. 
  
  **8)** public void max(function f1) - a func that's will take the max result of two func/cf, after giving a double to the 
    cf. 
  
  **9)** public void min(function f1) - a func that's will take the min result of two func/cf, after giving a double to the 
    cf. 
  
  **10)** public void comp(function f1) - a func that's will take the  result of f1 with a giving a double to the, 
      and will calculate the comp function with the answer. 
  
  **11)** public function left() - return the f1 of the complexfunction.
  
  **12)** public function right() - return the f2 of the complexfunction.  
  
  **13)** public Operation getOp() - return the operation between the two function.

  **14)** public double f(double x) - return the result of the comlexfunction with a giving double (as we say evrey 
          copmlexfunction could contains a lot of copmlex function).

  **15)** public function initFromString(String s) - bulid a complexfunction from a giving String.
 
  **16)** public function copy() - make a deep copy of complexfunction, (initialeze it with sending the toString of the 
          func  
      to the initFromString func's).

  **17)** public String toString() - represending the complexFunction in a String.
 
  
  **18)** public boolean equals(Object obj) - check's if the complexFunction identical to a giving object by checking if 
          they are have the same represnding toString, and if they are not equals, cheking if the result of the comperable 
          object are == to the copmpere func in a range of [-100,100] and delta 0.01.
 