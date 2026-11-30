
#include <iostream>
#include <vector>
#include <string>
#include <limits>
#include <iomanip>
using namespace std;

class Medication {
private:
    string name;
    string dosage;
    string schedule;

public:
    Medication(string n, string d, string s) {
        name = n;
        dosage = d;
        schedule = s;
    }

    void displayMedication() const {
        cout << "Medication Name: " << name << endl;
        cout << "Dosage: " << dosage << endl;
        cout << "Schedule: " << schedule << endl;
        cout << "--------------------------" << endl;
    }
};

class HealthSystem {
private:
    vector<Medication> medications;
    vector<int> heartRateRecords;

    // Store a valid heart-rate reading
    bool recordHeartRate(int reading) {
        if (reading <= 0)
            return false;

        heartRateRecords.push_back(reading);
        return true;
    }

    // Calculate average
    double getAverage() const {
        if (heartRateRecords.empty())
            return 0;

        double total = 0;

        for (int reading : heartRateRecords)
            total += reading;

        return total / heartRateRecords.size();
    }

    // Find highest reading
    int getHighest() const {
        if (heartRateRecords.empty())
            return 0;

        int highest = heartRateRecords[0];

        for (int reading : heartRateRecords) {
            if (reading > highest)
                highest = reading;
        }

        return highest;
    }

    // Find lowest reading
    int getLowest() const {
        if (heartRateRecords.empty())
            return 0;

        int lowest = heartRateRecords[0];

        for (int reading : heartRateRecords) {
            if (reading < lowest)
                lowest = reading;
        }

        return lowest;
    }

public:
    // Add medication
    void addMedication() {
        string name, dosage, schedule;

        cin.ignore(numeric_limits<streamsize>::max(), '\n');

        cout << "\nEnter medication name: ";
        getline(cin, name);

        cout << "Enter dosage: ";
        getline(cin, dosage);

        cout << "Enter schedule: ";
        getline(cin, schedule);

        if (name.empty() || dosage.empty() || schedule.empty()) {
            cout << "Please fill in all medication details.\n";
            return;
        }

        medications.push_back(
            Medication(name, dosage, schedule)
        );

        cout << "\nMedication added successfully!\n";
    }

    // Display medications
    void showMedications() const {
        cout << "\n===== MEDICATION RECORDS =====\n";

        if (medications.empty()) {
            cout << "No medications recorded.\n";
            return;
        }

        for (int i = 0; i < medications.size(); i++) {
            cout << "\nMedication #" << i + 1 << endl;
            medications[i].displayMedication();
        }
    }

    // Add heart rate
    void addHeartRate() {
        int reading;

        cout << "\nEnter heart rate (BPM): ";

        if (!(cin >> reading)) {
            cout << "Invalid input. Please enter a number.\n";
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            return;
        }

        if (recordHeartRate(reading)) {
            cout << "Heart rate recorded successfully!\n";
        } else {
            cout << "Invalid reading. Enter a positive number.\n";
        }
    }

    // Display heart-rate records
    void showHeartRateRecords() const {
        cout << "\n===== HEART RATE RECORDS =====\n";

        if (heartRateRecords.empty()) {
            cout << "No heart rate records available.\n";
            return;
        }

        for (int i = 0; i < heartRateRecords.size(); i++) {
            cout << "Record " << i + 1 << ": "
                 << heartRateRecords[i] << " BPM\n";
        }
    }

    // Calculate average
    void calculateAverage() const {
        if (heartRateRecords.empty()) {
            cout << "\nNo readings available.\n";
            return;
        }

        cout << fixed << setprecision(2);
        cout << "\nAverage Heart Rate: "
             << getAverage() << " BPM\n";
    }

    // Display statistics
    void showHeartRateStats() const {
        if (heartRateRecords.empty()) {
            cout << "\nNo readings available.\n";
            return;
        }

        cout << "\n===== HEART RATE STATISTICS =====\n";
        cout << "Highest Reading: " << getHighest() << " BPM\n";
        cout << "Lowest Reading: " << getLowest() << " BPM\n";
    }

    // Health advice
    void healthAdvice() const {
        cout << "\n===== GENERAL HEALTH ADVICE =====\n";

        if (heartRateRecords.empty()) {
            cout << "Record your heart rate to keep track "
                 << "of your readings.\n";
            return;
        }

        cout << "You have " << heartRateRecords.size()
             << " heart rate record(s).\n";

        cout << "\nHealth Tips:\n";
        cout << "1. Stay hydrated.\n";
        cout << "2. Get enough sleep and rest.\n";
        cout << "3. Maintain regular physical activity.\n";
        cout << "4. Record readings under consistent conditions.\n";
        cout << "5. Discuss repeated unusual readings with "
             << "a healthcare professional.\n";

    }

    // ==========================================
    // AUTOMATED TEST CASES
    // ==========================================
    void runTestCases() {
        cout << "\n====================================\n";
        cout << "       HEALTH SYSTEM TEST CASES\n";
        cout << "====================================\n";

        int passed = 0;
        int failed = 0;

        // Separate object to avoid changing real records
        HealthSystem test;

        // Test 1: Add medication
        test.medications.push_back(
            Medication("Vitamin C", "500 mg", "Morning")
        );

        bool result1 = test.medications.size() == 1;

        // Test 2: Accept valid heart rate
        bool result2 = test.recordHeartRate(75);

        // Test 3: Reject zero
        bool result3 = !test.recordHeartRate(0);

        // Test 4: Reject negative number
        bool result4 = !test.recordHeartRate(-10);

        // Add more readings for calculations
        test.recordHeartRate(85);
        test.recordHeartRate(95);

        // Test 5: Average calculation
        bool result5 = test.getAverage() == 85.0;

        // Test 6: Highest reading
        bool result6 = test.getHighest() == 95;

        // Test 7: Lowest reading
        bool result7 = test.getLowest() == 75;

        // Test 8: Empty records
        HealthSystem emptyTest;

        bool result8 =
            emptyTest.heartRateRecords.empty() &&
            emptyTest.getAverage() == 0 &&
            emptyTest.getHighest() == 0 &&
            emptyTest.getLowest() == 0;

        // Display results
        auto showResult = [&](string testName, bool result) {
            cout << testName << ": ";

            if (result) {
                cout << "[PASS]\n";
                passed++;
            } else {
                cout << "[FAIL]\n";
                failed++;
            }
        };

        showResult("Test 1 - Add medication", result1);
        showResult("Test 2 - Accept valid heart rate", result2);
        showResult("Test 3 - Reject zero heart rate", result3);
        showResult("Test 4 - Reject negative heart rate", result4);
        showResult("Test 5 - Calculate average", result5);
        showResult("Test 6 - Find highest reading", result6);
        showResult("Test 7 - Find lowest reading", result7);
        showResult("Test 8 - Handle empty records", result8);

        // Summary
        cout << "\n====================================\n";
        cout << "           TEST SUMMARY\n";
        cout << "====================================\n";

        cout << "Total Tests: " << passed + failed << endl;
        cout << "Passed: " << passed << endl;
        cout << "Failed: " << failed << endl;

        if (failed == 0)
            cout << "\nALL TESTS PASSED SUCCESSFULLY!\n";
        else
            cout << "\nSOME TESTS FAILED.\n";

        cout << "====================================\n";
    }

    // ==========================================
    // MAIN MENU
    // ==========================================
    void menu() {
        int choice;

        do {
            cout << "\n================================\n";
            cout << "      HEALTH MONITORING SYSTEM\n";
            cout << "================================\n";
            cout << "1. Add Medication\n";
            cout << "2. View Medications\n";
            cout << "3. Enter Heart Rate Reading\n";
            cout << "4. View Heart Rate Records\n";
            cout << "5. Calculate Average Heart Rate\n";
            cout << "6. View Heart Rate Statistics\n";
            cout << "7. Health Advice\n";
            cout << "8. Run Test Cases\n";
            cout << "9. Exit\n";
            cout << "================================\n";

            cout << "Enter your choice: ";

            if (!(cin >> choice)) {
                cout << "Invalid input. Enter a number.\n";

                cin.clear();
                cin.ignore(
                    numeric_limits<streamsize>::max(), '\n'
                );

                continue;
            }

            switch (choice) {
                case 1:
                    addMedication();
                    break;

                case 2:
                    showMedications();
                    break;

                case 3:
                    addHeartRate();
                    break;

                case 4:
                    showHeartRateRecords();
                    break;

                case 5:
                    calculateAverage();
                    break;

                case 6:
                    showHeartRateStats();
                    break;

                case 7:
                    healthAdvice();
                    break;

                case 8:
                    runTestCases();
                    break;

                case 9:
                    cout << "\nThank you for using "
                         << "Health Monitoring System!\n";
                    break;

                default:
                    cout << "\nInvalid choice. Try again.\n";
            }

        } while (choice != 9);
    }
};

// ==========================================
// MAIN FUNCTION
// ==========================================
int main() {
    HealthSystem health;
    health.menu();
    return 0;
}
