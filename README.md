# -cpp-student-management-system
#Student managment Systemm using C++
#include <iostream>
#include <vector>  
#include <string>
using namespace std;  
             
struct Student {     
    int roll;    
    string name;           
    float marks;         
};         
     
vector<Student> students;          
     
void addStudent() {   
    Student s;        
       
    cout << "\nEnter Roll Number: ";
    cin >> s.roll;

    for (auto student : students) {
        if (student.roll == s.roll) {
            cout << "Roll number already exists!\n";
            return; 
        }
    }

    cin.ignore();

    cout << "Enter Student Name: ";
    getline(cin, s.name);

    cout << "Enter Marks: ";
    cin >> s.marks;

    students.push_back(s);

    cout << "Student Added Successfully!\n";
}

void displayStudents() { 
    if (students.empty()) {
        cout << "\nNo student records found.\n";
        return;
    }

    for (auto s : students) {
        cout << "\nRoll Number: " << s.roll;
        cout << "\nName: " << s.name;
        cout << "\nMarks: " << s.marks;

        if (s.marks >= 90)
            cout << "\nGrade: A";
        else if (s.marks >= 75)
            cout << "\nGrade: B";
        else if (s.marks >= 60)
            cout << "\nGrade: C";
        else
            cout << "\nGrade: D";

        cout << "\n-------------------\n";
    }
}

void searchStudent() {
    int roll;
    cout << "\nEnter Roll Number: ";
    cin >> roll;

    for (auto s : students) {
        if (s.roll == roll) {
            cout << "\nStudent Found!";
            cout << "\nName: " << s.name;
            cout << "\nMarks: " << s.marks << endl;
            return;
        }
    }

    cout << "Student Not Found!\n";
}

int main() {
    int choice;

    do {
        cout << "\n===== STUDENT MANAGEMENT SYSTEM =====";
        cout << "\n1. Add Student";
        cout << "\n2. Display Students";
        cout << "\n3. Search Student";
        cout << "\n4. Exit";
        cout << "\nEnter Choice: ";

        cin >> choice;
 
        switch (choice) {
            case 1:
                addStudent();
                break;

            case 2:
                displayStudents();
                break;

            case 3:
                searchStudent();
                break;

            case 4:
                cout << "Thank You!";
                break;

            default:
                cout << "Invalid Choice!";
        }

    } while (choice != 4);

    return 0;
} 
