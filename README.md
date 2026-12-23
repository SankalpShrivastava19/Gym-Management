
#include <iostream>
#include <fstream>
#include <sstream>
#include <vector>
#include <string>
#include <limits>
using namespace std;

// Class for Member
class Member
{
public:
    int id;
    string name;
    string phone;
    string plan;
    double fee;
    double paid;

    void display()
    {
        cout << "\nID: " << id;
        cout << "\nName: " << name;
        cout << "\nPhone: " << phone;
        cout << "\nPlan: " << plan;
        cout << "\nTotal Fee: " << fee;
        cout << "\nPaid: " << paid;
        cout << "\nRemaining: " << fee - paid;
        cout << "\n----------------------\n";
    }
};

// Class for Trainer
class Trainer
{
public:
    int id;
    string name;
    string specialization;
    string phone;

    void display()
    {
        cout << "\nTrainer ID: " << id;
        cout << "\nName: " << name;
        cout << "\nSpecialization: " << specialization;
        cout << "\nPhone: " << phone;
        cout << "\n----------------------\n";
    }
};

// Main Gym Management Class
class GymManagementSystem
{
private:
    vector<Member> members;
    vector<Trainer> trainers;

    // Load member records from file
    void loadMembers()
    {
        members.clear();
        ifstream file("members.txt");
        string line;

        while (getline(file, line))
        {
            stringstream ss(line);
            Member m;
            string id, fee, paid;

            getline(ss, id, '|');
            getline(ss, m.name, '|');
            getline(ss, m.phone, '|');
            getline(ss, m.plan, '|');
            getline(ss, fee, '|');
            getline(ss, paid, '|');

            try
            {
                m.id = stoi(id);
                m.fee = stod(fee);
                m.paid = stod(paid);
                members.push_back(m);
            }
            catch (...)
            {
                // Ignore an invalid record
            }
        }
        file.close();
    }

    // Save member records
    void saveMembers()
    {
        ofstream file("members.txt");

        for (int i = 0; i < members.size(); i++)
        {
            file << members[i].id << "|"
                 << members[i].name << "|"
                 << members[i].phone << "|"
                 << members[i].plan << "|"
                 << members[i].fee << "|"
                 << members[i].paid << "\n";
        }

        file.close();
    }

    // Load trainers
    void loadTrainers()
    {
        trainers.clear();
        ifstream file("trainers.txt");
        string line;

        while (getline(file, line))
        {
            stringstream ss(line);
            Trainer t;
            string id;

            getline(ss, id, '|');
            getline(ss, t.name, '|');
            getline(ss, t.specialization, '|');
            getline(ss, t.phone, '|');

            try
            {
                t.id = stoi(id);
                trainers.push_back(t);
            }
            catch (...)
            {
                // Ignore invalid record
            }
        }
        file.close();
    }

    // Save trainers
    void saveTrainers()
    {
        ofstream file("trainers.txt");

        for (int i = 0; i < trainers.size(); i++)
        {
            file << trainers[i].id << "|"
                 << trainers[i].name << "|"
                 << trainers[i].specialization << "|"
                 << trainers[i].phone << "\n";
        }

        file.close();
    }

    int findMember(int id)
    {
        for (int i = 0; i < members.size(); i++)
        {
            if (members[i].id == id)
                return i;
        }
        return -1;
    }

public:

    // Constructor
    GymManagementSystem()
    {
        loadMembers();
        loadTrainers();
    }

    // Add new member
    void addMember()
    {
        Member m;

        cout << "\nEnter Member ID: ";
        cin >> m.id;

        if (findMember(m.id) != -1)
        {
            cout << "Member ID already exists!\n";
            return;
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        cout << "Enter Name: ";
        getline(cin, m.name);

        cout << "Enter Phone: ";
        getline(cin, m.phone);

        cout << "\nSelect Membership Plan";
        cout << "\n1. Monthly - Rs. 1000";
        cout << "\n2. Quarterly - Rs. 2700";
        cout << "\n3. Yearly - Rs. 9000";
        cout << "\nEnter choice: ";

        int choice;
        cin >> choice;

        if (choice == 1)
        {
            m.plan = "Monthly";
            m.fee = 1000;
        }
        else if (choice == 2)
        {
            m.plan = "Quarterly";
            m.fee = 2700;
        }
        else if (choice == 3)
        {
            m.plan = "Yearly";
            m.fee = 9000;
        }
        else
        {
            cout << "Invalid plan!\n";
            return;
        }

        m.paid = 0;

        members.push_back(m);
        saveMembers();

        cout << "\nMember Registered Successfully!\n";
    }

    // Display all members
    void viewMembers()
    {
        if (members.empty())
        {
            cout << "\nNo members found!\n";
            return;
        }

        for (int i = 0; i < members.size(); i++)
        {
            members[i].display();
        }
    }

    // Search member
    void searchMember()
    {
        int id;
        cout << "\nEnter Member ID: ";
        cin >> id;

        int index = findMember(id);

        if (index != -1)
            members[index].display();
        else
            cout << "\nMember Not Found!\n";
    }

    // Update member
    void updateMember()
    {
        int id;
        cout << "\nEnter Member ID to Update: ";
        cin >> id;

        int index = findMember(id);

        if (index == -1)
        {
            cout << "Member Not Found!\n";
            return;
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        cout << "Enter New Name: ";
        getline(cin, members[index].name);

        cout << "Enter New Phone: ";
        getline(cin, members[index].phone);

        saveMembers();

        cout << "\nMember Updated Successfully!\n";
    }

    // Delete member
    void deleteMember()
    {
        int id;
        cout << "\nEnter Member ID to Delete: ";
        cin >> id;

        int index = findMember(id);

        if (index == -1)
        {
            cout << "Member Not Found!\n";
            return;
        }

        members.erase(members.begin() + index);
        saveMembers();

        cout << "\nMember Deleted Successfully!\n";
    }

    // Record fee payment
    void payFee()
    {
        int id;
        double amount;

        cout << "\nEnter Member ID: ";
        cin >> id;

        int index = findMember(id);

        if (index == -1)
        {
            cout << "Member Not Found!\n";
            return;
        }

        cout << "Total Fee: Rs. " << members[index].fee;
        cout << "\nAlready Paid: Rs. " << members[index].paid;
        cout << "\nRemaining: Rs. "
             << members[index].fee - members[index].paid;

        cout << "\nEnter Payment Amount: Rs. ";
        cin >> amount;

        if (amount <= 0 ||
            amount > members[index].fee - members[index].paid)
        {
            cout << "Invalid Payment Amount!\n";
            return;
        }

        members[index].paid += amount;
        saveMembers();

        ofstream file("payments.txt", ios::app);
        file << id << " " << amount << "\n";
        file.close();

        cout << "\nPayment Recorded Successfully!\n";
    }

    // Add trainer
    void addTrainer()
    {
        Trainer t;

        cout << "\nEnter Trainer ID: ";
        cin >> t.id;

        for (int i = 0; i < trainers.size(); i++)
        {
            if (trainers[i].id == t.id)
            {
                cout << "Trainer ID already exists!\n";
                return;
            }
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        cout << "Enter Trainer Name: ";
        getline(cin, t.name);

        cout << "Enter Specialization: ";
        getline(cin, t.specialization);

        cout << "Enter Phone: ";
        getline(cin, t.phone);

        trainers.push_back(t);
        saveTrainers();

        cout << "\nTrainer Added Successfully!\n";
    }

    // View trainers
    void viewTrainers()
    {
        if (trainers.empty())
        {
            cout << "\nNo Trainers Found!\n";
            return;
        }

        for (int i = 0; i < trainers.size(); i++)
        {
            trainers[i].display();
        }
    }

    // Mark attendance
    void markAttendance()
    {
        int id;
        string date;

        cout << "\nEnter Member ID: ";
        cin >> id;

        if (findMember(id) == -1)
        {
            cout << "Member Not Found!\n";
            return;
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        cout << "Enter Date (DD-MM-YYYY): ";
        getline(cin, date);

        ofstream file("attendance.txt", ios::app);

        file << id << " " << date << "\n";
        file.close();

        cout << "\nAttendance Marked Successfully!\n";
    }

    // Dashboard
    void dashboard()
    {
        double collection = 0;

        for (int i = 0; i < members.size(); i++)
        {
            collection += members[i].paid;
        }

        cout << "\n========== GYM DASHBOARD ==========";
        cout << "\nTotal Members: " << members.size();
        cout << "\nTotal Trainers: " << trainers.size();
        cout << "\nTotal Fee Collected: Rs. " << collection;
        cout << "\n===================================\n";
    }

    // Main menu
    void menu()
    {
        int choice;

        do
        {
            cout << "\n\n===== FITNESS CLUB MANAGEMENT =====";
            cout << "\n1. Add Member";
            cout << "\n2. View Members";
            cout << "\n3. Search Member";
            cout << "\n4. Update Member";
            cout << "\n5. Delete Member";
            cout << "\n6. Pay Membership Fee";
            cout << "\n7. Add Trainer";
            cout << "\n8. View Trainers";
            cout << "\n9. Mark Attendance";
            cout << "\n10. Gym Dashboard";
            cout << "\n0. Exit";
            cout << "\nEnter Your Choice: ";

            cin >> choice;

            switch (choice)
            {
                case 1: addMember(); break;
                case 2: viewMembers(); break;
                case 3: searchMember(); break;
                case 4: updateMember(); break;
                case 5: deleteMember(); break;
                case 6: payFee(); break;
                case 7: addTrainer(); break;
                case 8: viewTrainers(); break;
                case 9: markAttendance(); break;
                case 10: dashboard(); break;
                case 0: cout << "\nThank You! Program Closed.\n"; break;
                default: cout << "\nInvalid Choice!\n";
            }

        } while (choice != 0);
    }
};

// Main Function
int main()
{
    GymManagementSystem gym;

    gym.menu();

    return 0;
}

