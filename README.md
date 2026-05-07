#include <iostream>
using namespace std;
class User {
protected:
    string name, password;
public:
    bool login(string n, string p) {
        return (name == n && password == p);
    }
    string getName() { return name; }
    string getPass() { return password; }
};
class Voter : public User {
    bool voted;
public:
    Voter() {
        voted = false;
    }
    void setVoter(string n, string p, bool v) {
        name = n;
        password = p;
        voted = v;
    }
    bool hasVoted() { return voted; }
    void setVoted() { voted = true; }
};
class Candidate {
    int id, votes;
    string name;
public:
    void setCandidate(int i, string n, int v) {
        id = i;
        name = n;
        votes = v;
    }
    int getId() { return id; }
    string getName() { return name; }
    int getVotes() { return votes; }
    void addVote() { votes++; }
    void display() {
        cout << id << ". " << name << " | Votes: " << votes << endl;
    }
};
Candidate candidates[5];
Voter voters[100];
int voterCount = 0;
void initCandidates() {
    candidates[0].setCandidate(1, "BJP", 0);
    candidates[1].setCandidate(2, "INC", 0);
    candidates[2].setCandidate(3, "TMC", 0);
    candidates[3].setCandidate(4, "SP", 0);
    candidates[4].setCandidate(5, "BSP", 0);
}
int main() {
    initCandidates();
    string adminId = "Chirag Namdeo";
    string adminPass = "1234";
    int choice;
    do {
        cout << "\n===== E-VOTING SYSTEM =====\n";
        cout << "1. Admin Login\n";
        cout << "2. Voter Login\n";
        cout << "3. Exit\n";
        cout << "Enter choice: ";
        cin >> choice;
        if (choice == 1) {
            string id, pass;
            cout << "Enter Admin Name: ";
            cin >> id;
            cout << "Enter Password: ";
            cin >> pass;
            if (id == adminId && pass == adminPass) {
                int ch;
                do {
                    cout << "\n--- ADMIN PANEL ---\n";
                    cout << "1. Register Voter\n";
                    cout << "2. View Results\n";
                    cout << "3. Logout\n";
                    cin >> ch;
                    if (ch == 1) {
                        string vname, vpass;
                        cout << "Enter Voter Name: ";
                        cin >> vname;
                        cout << "Enter Password: ";
                        cin >> vpass;
                        voters[voterCount].setVoter(vname, vpass, false);
                        voterCount++;
                        cout << "Voter Registered Successfully!\n";
                    }
                    else if (ch == 2) {
                        cout << "\n--- RESULTS ---\n";
                        for (int i = 0; i < 5; i++) {
                            candidates[i].display();
                        }
                    }
                } while (ch != 3);
            }
            else {
                cout << "Invalid Admin Login!\n";
            }
        }
        else if (choice == 2) {
            string vname, vpass;
            cout << "Enter Voter Name: ";
            cin >> vname;
            cout << "Enter Password: ";
            cin >> vpass;
            bool found = false;
            for (int i = 0; i < voterCount; i++) {
                if (voters[i].login(vname, vpass)) {
                    found = true;
                    cout << "Welcome, " << vname << "!\n";
                    if (voters[i].hasVoted()) {
                        cout << "You have already voted!\n";
                        break;
                    }
                    cout << "\n--- Candidates ---\n";
                    for (int j = 0; j < 5; j++) {
                        candidates[j].display();
                    }
                    int vote;
                    cout << "Enter candidate ID: ";
                    cin >> vote;
                    if (vote >= 1 && vote <= 5) {
                        candidates[vote - 1].addVote();
                        voters[i].setVoted();
                        cout << "Vote Cast Successfully!\n";
                    }
                    else {
                        cout << "Invalid Candidate ID!\n";
                    }
                    break;
                }
            }
            if (!found) {
                cout << "Invalid Voter Login!\n";
            }
        }
    } while (choice != 3);
    cout << "Thank You!\n";
    return 0;
}
