Operator overloading:  
  int operator+(Cents& c, int& x){} OK  
  int operator+(int& x, Cents& c){} NOT OK  
Cause to overload operation+, we must add + as a member function of the left operand. This is the reason why << operator is overloaded as friend or external function.  