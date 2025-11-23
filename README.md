# calculate-total-amount-of-tax
c++
#include <iostream>
using namespace std;

int main() { 
    string item = "Laptop";
    double price = 50000;
    int quantity = 2;
    const double sales_tax = 0.10;//sales tax is=10%
    //For tax calculation
    double totalwithouttax = price * quantity;
    double total = totalwithouttax + (totalwithouttax *sales_tax);
    //for output
    cout << "Item: " << item << endl;
    cout << "Price:" << price << endl;
    cout << "Quantity: " << quantity << endl;
    cout << "Total (with Tax): " << total << endl;
    return 0;

}
