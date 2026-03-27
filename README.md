# pat1-subtask2
#include <iostream>
using namespace std;

int main() {
    int temp1, temp2, temp3; 

    // Input readings 
    cout << "Enter the first temperature reading: ";
    cin >> temp1;

    cout << "Enter the second temperature reading: ";
    cin >> temp2;  

    cout << "Enter the third temperature reading: ";
    cin >> temp3;

    // Check if second reading increases
    if (temp2 > temp1) {
        cout << "Oil is heating correctly." << endl;
    } else {
        cout << "Reduce fryer heat before taking the third reading." << endl;
    }

    // Check if third reading increases compared to second
    if (temp3 > temp2) {
        cout << "Temperature is still rising." << endl;
    } else {
        cout << "Increase the fryer heat before taking the third reading." << endl;
    }

    // Final temperature check
    if (temp3 >= 150 && temp3 <= 190) {
        cout << "Oil is ready for frying!" << endl;
    } else {
        cout << "Oil is not ready for frying." << endl;
    }

    return 0;
}
