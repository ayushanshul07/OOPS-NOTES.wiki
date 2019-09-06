`#include "pch.h"
#include <iostream>


class Calculator {
private:
	int value;
public:
	Calculator() :value(0) {}
	Calculator& add(int val) { value += val; return *this; }
	Calculator& sub(int val) { value -= val; return *this; }
	Calculator& mul(int val) { value *= val; return *this; }

	int getVal() { return value; }
};



int main()
{
	Calculator cal;
	cal.add(5).mul(6).sub(2); //chaining

	std::cout << cal.getVal() << std::endl;
	return 0;
}


`