# calculate-total-amount-of-tax
c++
#include <iostream>
using namespace std;

int main() { 
    string item = "Laptop";
    double price = 50000;
    int quantity = 2;
    const double sales_tax = 0.10;//sales tax is=10%
    // hammad latif
    double totalwithouttax = price * quantity;
    /*name=hammad
    department= software engineering
    section=A*/
    double total = totalwithouttax + (totalwithouttax *sales_tax);
    //for output
    cout << "Item: " << item << endl;
    cout << "Price:" << price << endl;
    cout << "Quantity: " << quantity << endl;
    cout << "Total (with Tax): " << total << endl;
    return 0;

}
