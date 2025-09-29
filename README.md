#include <iostream> 

using namespace std;

int main() 
{ 
    int num1, num2;
    
    //Ask the user for 2 numbers
    
    cout << "Enter the first number";
    cin >> num1;
    cout << "Enter the second number";
    cin >> num2;
    
    //Perform Calucations
    int sum = num1 + num2;
    int difference = num1 - num2;
    int product = num1 * num2;
    int remainder = num1 % num2;
    
    //Print Results
    cout << "Sum:" << sum << endl;
    cout << "Difference:" << difference << endl;
    cout << "Product:" << product << endl;
    cout << "Remainder:" << remainder << endl;
    return 0;
}
