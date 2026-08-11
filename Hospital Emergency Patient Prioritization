#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <limits.h>

#define MAX_PATIENTS 100


/* =========================================================
                        PATIENT STRUCTURE
   ========================================================= */

struct Patient
{
    char name[50];
    int age;
    int condition;
    int emergencyLevel;
    int arrivalTime;
};


/* =========================================================
                        UI FUNCTIONS
   ========================================================= */

void printLine()
{
    printf("====================================================================\n");
}

void printSmallLine()
{
    printf("--------------------------------------------------------------------\n");
}

void clearScreen()
{
#ifdef _WIN32
    system("cls");
#else
    system("clear");
#endif
}

void pressEnter()
{
    char input[10];

    printf("\nPress ENTER to continue...");
    fgets(input, sizeof(input), stdin);
}

void showTitle(const char title[])
{
    printf("\n");
    printLine();
    printf("                    %s\n", title);
    printLine();
}


/* =========================================================
                    SAFE INPUT FUNCTIONS
   ========================================================= */

/*
   Reads a complete line safely.
*/
void readLine(char text[], int size)
{
    int length;
    int ch;

    if (fgets(text, size, stdin) == NULL)
    {
        text[0] = '\0';
        return;
    }

    length = strlen(text);

    /*
       If input was longer than the array,
       clear the remaining characters.
    */
    if (length > 0 && text[length - 1] != '\n')
    {
        while ((ch = getchar()) != '\n' && ch != EOF)
        {
            /* Clear remaining input */
        }
    }

    text[strcspn(text, "\n")] = '\0';
}


/*
   Reads an integer safely.

   Accepted:
       123
       45

   Rejected:
       abc
       12abc
       1.5
       empty input
*/
int readInteger(const char prompt[])
{
    char input[100];
    char *end;
    long value;

    while (1)
    {
        printf("%s", prompt);

        readLine(input, sizeof(input));

        if (strlen(input) == 0)
        {
            printf("[ERROR] Input cannot be empty.\n");
            continue;
        }

        value = strtol(input, &end, 10);

        while (isspace((unsigned char)*end))
        {
            end++;
        }

        if (end != input &&
            *end == '\0' &&
            value >= INT_MIN &&
            value <= INT_MAX)
        {
            return (int)value;
        }

        printf("[ERROR] Invalid input! Numbers only.\n");
    }
}


/*
   Check whether a string contains
   only letters and spaces.
*/
int isLettersAndSpaces(const char text[])
{
    int i;
    int hasLetter = 0;

    if (strlen(text) == 0)
    {
        return 0;
    }

    for (i = 0; text[i] != '\0'; i++)
    {
        if (isalpha((unsigned char)text[i]))
        {
            hasLetter = 1;
        }
        else if (text[i] == ' ')
        {
            continue;
        }
        else
        {
            return 0;
        }
    }

    return hasLetter;
}


/*
   Read patient name.
*/
void readName(
    const char prompt[],
    char text[],
    int size)
{
    while (1)
    {
        printf("%s", prompt);

        readLine(text, size);

        if (isLettersAndSpaces(text))
        {
            return;
        }

        printf("\n");
        printf("[ERROR] Invalid name!\n");
        printf("Use letters and spaces only.\n\n");
    }
}


/*
   Read username/password.
   Spaces are not allowed.
*/
void readAccountText(
    const char prompt[],
    char text[],
    int size)
{
    int i;
    int valid;

    while (1)
    {
        printf("%s", prompt);

        readLine(text, size);

        valid = 1;

        if (strlen(text) == 0)
        {
            valid = 0;
        }

        for (i = 0; text[i] != '\0'; i++)
        {
            if (isspace((unsigned char)text[i]))
            {
                valid = 0;
                break;
            }
        }

        if (valid)
        {
            return;
        }

        printf("\n");
        printf("[ERROR] Input cannot be empty or contain spaces.\n\n");
    }
}


/* =========================================================
                    MEDICAL CONDITIONS
   ========================================================= */

void showConditions()
{
    printf("\n");
    printf("                    MEDICAL CONDITION\n");
    printSmallLine();

    printf("  1. Chest Pain\n");
    printf("  2. Severe Bleeding\n");
    printf("  3. Breathing Difficulty\n");
    printf("  4. Head Injury\n");
    printf("  5. Fracture\n");
    printf("  6. Burn\n");
    printf("  7. Abdominal Pain\n");
    printf("  8. High Fever\n");
    printf("  9. Poisoning\n");
    printf(" 10. Other Emergency\n");

    printSmallLine();
}


const char *getConditionName(int condition)
{
    switch (condition)
    {
        case 1:
            return "Chest Pain";

        case 2:
            return "Severe Bleeding";

        case 3:
            return "Breathing Difficulty";

        case 4:
            return "Head Injury";

        case 5:
            return "Fracture";

        case 6:
            return "Burn";

        case 7:
            return "Abdominal Pain";

        case 8:
            return "High Fever";

        case 9:
            return "Poisoning";

        case 10:
            return "Other Emergency";

        default:
            return "Unknown";
    }
}


/* =========================================================
                    EMERGENCY LEVEL
   ========================================================= */

const char *getEmergencyName(int level)
{
    switch (level)
    {
        case 1:
            return "Critical";

        case 2:
            return "Serious";

        case 3:
            return "Moderate";

        case 4:
            return "Minor";

        case 5:
            return "Non-Urgent";

        default:
            return "Unknown";
    }
}


/* =========================================================
                    ADMIN ACCOUNT
   ========================================================= */

int adminExists()
{
    FILE *file;

    file = fopen("admin.txt", "r");

    if (file == NULL)
    {
        return 0;
    }

    fclose(file);

    return 1;
}


void createAdmin()
{
    FILE *file;

    char username[50];
    char password[50];
    char confirmPassword[50];

    clearScreen();

    showTitle("ADMIN ACCOUNT SETUP");

    readAccountText(
        "\nEnter Username: ",
        username,
        sizeof(username)
    );

    readAccountText(
        "Enter Password: ",
        password,
        sizeof(password)
    );

    readAccountText(
        "Confirm Password: ",
        confirmPassword,
        sizeof(confirmPassword)
    );

    if (strcmp(password, confirmPassword) != 0)
    {
        printf("\n");
        printSmallLine();

        printf("[ERROR] Passwords do not match.\n");

        printSmallLine();

        pressEnter();

        return;
    }

    file = fopen("admin.txt", "w");

    if (file == NULL)
    {
        printf("\n[ERROR] Could not save admin account.\n");

        pressEnter();

        return;
    }

    fprintf(file, "%s\n", username);
    fprintf(file, "%s\n", password);

    fclose(file);

    printf("\n");
    printSmallLine();

    printf("[SUCCESS] Admin account saved successfully.\n");

    printSmallLine();

    pressEnter();
}


/* =========================================================
                         ADMIN LOGIN
   ========================================================= */

int adminLogin()
{
    FILE *file;

    char savedUsername[50];
    char savedPassword[50];

    char username[50];
    char password[50];

    int attempts = 0;

    file = fopen("admin.txt", "r");

    if (file == NULL)
    {
        printf("\n[ERROR] No admin account found.\n");
        printf("Please create an account first.\n");

        pressEnter();

        return 0;
    }

    fscanf(file, "%49s", savedUsername);
    fscanf(file, "%49s", savedPassword);

    fclose(file);

    while (attempts < 3)
    {
        clearScreen();

        showTitle("ADMIN LOGIN");

        readAccountText(
            "\nUsername: ",
            username,
            sizeof(username)
        );

        readAccountText(
            "Password: ",
            password,
            sizeof(password)
        );

        if (strcmp(username, savedUsername) == 0 &&
            strcmp(password, savedPassword) == 0)
        {
            printf("\n");
            printSmallLine();

            printf("[SUCCESS] Login successful!\n");
            printf("Welcome, Administrator.\n");

            printSmallLine();

            pressEnter();

            return 1;
        }

        attempts++;

        printf("\n");
        printSmallLine();

        printf("[ERROR] Incorrect username or password.\n");
        printf("Failed Attempts: %d / 3\n", attempts);

        printSmallLine();

        if (attempts == 3)
        {
            printf("\n");
            printLine();

            printf("                    ACCESS BLOCKED\n");

            printLine();

            printf("\nThree failed login attempts detected.\n");
            printf("The program will now close.\n");

            pressEnter();

            return -1;
        }

        pressEnter();
    }

    return 0;
}


/* =========================================================
                    ADMIN CONTROL PANEL
   ========================================================= */

int adminPanel()
{
    int choice;
    int result;

    while (1)
    {
        clearScreen();

        showTitle(
            "HOSPITAL EMERGENCY PRIORITY SYSTEM"
        );

        printf("\n");
        printf("                    ADMIN CONTROL PANEL\n");

        printSmallLine();

        printf("\n");
        printf("  +-----------------------------------------------+\n");
        printf("  |  1. Create / Change Admin Account             |\n");
        printf("  |  2. Login                                     |\n");
        printf("  |  3. Exit                                      |\n");
        printf("  +-----------------------------------------------+\n");

        printf("\n");
        printSmallLine();

        choice = readInteger("Enter your choice: ");

        if (choice == 1)
        {
            createAdmin();
        }

        else if (choice == 2)
        {
            if (!adminExists())
            {
                printf("\n");
                printSmallLine();

                printf("[ERROR] No admin account exists.\n");
                printf("Create an account first.\n");

                printSmallLine();

                pressEnter();
            }
            else
            {
                result = adminLogin();

                if (result == 1)
                {
                    return 1;
                }

                if (result == -1)
                {
                    return -1;
                }
            }
        }

        else if (choice == 3)
        {
            return 0;
        }

        else
        {
            printf("\n");
            printf("[ERROR] Please select 1, 2 or 3.\n");

            pressEnter();
        }
    }
}


/* =========================================================
                    PATIENT INPUT
   ========================================================= */

int readAge()
{
    int age;

    while (1)
    {
        age = readInteger("Patient Age: ");

        if (age >= 1 && age <= 120)
        {
            return age;
        }

        printf("\n");
        printf("[ERROR] Age must be between 1 and 120.\n\n");
    }
}


int readCondition()
{
    int condition;

    while (1)
    {
        showConditions();

        condition = readInteger(
            "\nSelect Condition (1-10): "
        );

        if (condition >= 1 && condition <= 10)
        {
            return condition;
        }

        printf("\n");
        printf("[ERROR] Please select a number from 1 to 10.\n\n");
    }
}


int readEmergencyLevel()
{
    int level;

    while (1)
    {
        printf("\n");
        printf("                    EMERGENCY LEVEL\n");

        printSmallLine();

        printf("  1 -> Critical / Life Threatening\n");
        printf("  2 -> Serious\n");
        printf("  3 -> Moderate\n");
        printf("  4 -> Minor\n");
        printf("  5 -> Non-Urgent\n");

        printSmallLine();

        level = readInteger(
            "\nEnter Emergency Level (1-5): "
        );

        if (level >= 1 && level <= 5)
        {
            return level;
        }

        printf("\n");
        printf("[ERROR] Emergency level must be between 1 and 5.\n");
    }
}


int readArrivalTime()
{
    int time;
    int hour;
    int minute;

    while (1)
    {
        printf("\n");
        printf("                    ARRIVAL TIME\n");

        printSmallLine();

        printf("Enter time in HHMM format.\n\n");

        printf("Examples:\n");
        printf("  09:30 -> enter 930\n");
        printf("  14:25 -> enter 1425\n");
        printf("  18:45 -> enter 1845\n");

        printSmallLine();

        time = readInteger(
            "\nArrival Time: "
        );

        if (time >= 0 && time <= 2359)
        {
            hour = time / 100;
            minute = time % 100;

            if (hour <= 23 && minute <= 59)
            {
                return time;
            }
        }

        printf("\n");
        printf("[ERROR] Invalid time!\n");
        printf("Please enter a valid HHMM time.\n");
    }
}


void addPatient(
    struct Patient patients[],
    int *count)
{
    if (*count >= MAX_PATIENTS)
    {
        printf("\n[ERROR] Maximum patient limit reached.\n");

        pressEnter();

        return;
    }

    clearScreen();

    showTitle("ADD NEW PATIENT");

    readName(
        "\nPatient Name: ",
        patients[*count].name,
        sizeof(patients[*count].name)
    );

    patients[*count].age = readAge();

    patients[*count].condition =
        readCondition();

    patients[*count].emergencyLevel =
        readEmergencyLevel();

    patients[*count].arrivalTime =
        readArrivalTime();

    (*count)++;

    printf("\n");
    printSmallLine();

    printf("[SUCCESS] Patient added successfully!\n");

    printSmallLine();

    pressEnter();
}


/* =========================================================
                     WAITING LIST
   ========================================================= */

void displayPatients(
    struct Patient patients[],
    int count)
{
    int i;

    clearScreen();

    showTitle("CURRENT EMERGENCY WAITING LIST");

    if (count == 0)
    {
        printf("\n");
        printf("                    NO PATIENTS WAITING\n");

        pressEnter();

        return;
    }

    printf("\n");

    printf(
        " %-4s %-18s %-5s %-22s %-7s %-12s %-8s\n",
        "No.",
        "Patient",
        "Age",
        "Condition",
        "Level",
        "Priority",
        "Arrival"
    );

    printSmallLine();

    for (i = 0; i < count; i++)
    {
        printf(
            " %-4d %-18s %-5d %-22s %-7d %-12s %04d\n",
            i + 1,
            patients[i].name,
            patients[i].age,
            getConditionName(
                patients[i].condition
            ),
            patients[i].emergencyLevel,
            getEmergencyName(
                patients[i].emergencyLevel
            ),
            patients[i].arrivalTime
        );
    }

    printSmallLine();

    printf(
        "Total Patients Waiting: %d\n",
        count
    );

    pressEnter();
}


/* =========================================================
                    GREEDY ALGORITHM
   ========================================================= */

/*
   Priority rule:

   Level 1 = highest
   Level 5 = lowest

   If levels are equal:
   Earlier arrival = higher priority.
*/
int findNextPatient(
    struct Patient patients[],
    int count)
{
    int i;
    int best = 0;

    for (i = 1; i < count; i++)
    {
        if (
            patients[i].emergencyLevel <
            patients[best].emergencyLevel
        )
        {
            best = i;
        }

        else if (
            patients[i].emergencyLevel ==
            patients[best].emergencyLevel
        )
        {
            if (
                patients[i].arrivalTime <
                patients[best].arrivalTime
            )
            {
                best = i;
            }
        }
    }

    return best;
}


/* =========================================================
                    TREATMENT PRIORITY
   ========================================================= */

void showTreatmentOrder(
    struct Patient patients[],
    int count)
{
    struct Patient temp[MAX_PATIENTS];

    int i;
    int best;

    clearScreen();

    showTitle("FINAL TREATMENT PRIORITY");

    if (count == 0)
    {
        printf("\nNo patients are waiting.\n");

        pressEnter();

        return;
    }

    for (i = 0; i < count; i++)
    {
        temp[i] = patients[i];
    }

    printf("\n");
    printf("                    TREATMENT ORDER\n");

    printSmallLine();

    for (i = 0; i < count; i++)
    {
        best = findNextPatient(
            temp,
            count - i
        );

        printf(
            "\n %d. %-18s | Level %d | %s | Arrival %04d\n",
            i + 1,
            temp[best].name,
            temp[best].emergencyLevel,
            getConditionName(temp[best].condition),
            temp[best].arrivalTime
        );

        temp[best] =
            temp[count - i - 1];
    }

    printf("\n");
    printSmallLine();

    printf("Priority Rules:\n");
    printf("1. Lower emergency level = higher priority.\n");
    printf("2. Same level = earlier arrival first.\n");

    pressEnter();
}


/* =========================================================
             STEP-BY-STEP GREEDY VISUALIZATION
   ========================================================= */

void visualizeGreedy(
    struct Patient patients[],
    int count)
{
    struct Patient remaining[MAX_PATIENTS];
    struct Patient treatmentOrder[MAX_PATIENTS];

    int remainingCount;
    int currentBest;

    int i;
    int j;

    if (count == 0)
    {
        clearScreen();

        showTitle(
            "GREEDY ALGORITHM VISUALIZATION"
        );

        printf("\nNo patients are available.\n");

        pressEnter();

        return;
    }

    /*
       Copy patients so visualization
       does not modify the actual waiting list.
    */

    for (i = 0; i < count; i++)
    {
        remaining[i] = patients[i];
    }

    remainingCount = count;


    /*
       Each loop represents one
       greedy selection.
    */

    for (i = 0; i < count; i++)
    {
        clearScreen();

        showTitle(
            "GREEDY ALGORITHM VISUALIZATION"
        );

        printf("\n");
        printf(
            "                    STEP %d / %d\n",
            i + 1,
            count
        );

        printSmallLine();


        /* -------------------------------------------------
                         GREEDY RULE
           ------------------------------------------------- */

        printf("\nGREEDY RULE\n");
        printf("-----------\n");

        printf(
            "1. Lower emergency level = higher priority.\n"
        );

        printf(
            "2. Same level = earlier arrival first.\n"
        );


        /* -------------------------------------------------
                    CURRENT WAITING PATIENTS
           ------------------------------------------------- */

        printf("\n");
        printSmallLine();

        printf("PATIENTS CURRENTLY WAITING\n");

        printSmallLine();

        printf("\n");

        printf(
            " %-4s %-18s %-8s %-22s %-8s\n",
            "No.",
            "Patient",
            "Level",
            "Condition",
            "Arrival"
        );

        printSmallLine();

        for (j = 0; j < remainingCount; j++)
        {
            printf(
                " %-4d %-18s %-8d %-22s %04d\n",
                j + 1,
                remaining[j].name,
                remaining[j].emergencyLevel,
                getConditionName(
                    remaining[j].condition
                ),
                remaining[j].arrivalTime
            );
        }

        printSmallLine();


        /* -------------------------------------------------
                      INITIAL CANDIDATE
           ------------------------------------------------- */

        currentBest = 0;

        printf("\n");
        printLine();

        printf(
            "              STEP %d: INITIAL CANDIDATE\n",
            i + 1
        );

        printLine();

        printf("\n");

        printf(
            "Temporarily considering:\n\n"
        );

        printf(
            "Candidate : %s\n",
            remaining[currentBest].name
        );

        printf(
            "Level     : %d\n",
            remaining[currentBest].emergencyLevel
        );

        printf(
            "Arrival   : %04d\n",
            remaining[currentBest].arrivalTime
        );

        printf("\n");

        printf(
            "This is NOT the final selection yet.\n"
        );

        printf(
            "Every remaining patient must be compared.\n"
        );

        pressEnter();


        /* -------------------------------------------------
                         COMPARISONS
           ------------------------------------------------- */

        for (j = 1; j < remainingCount; j++)
        {
            clearScreen();

            showTitle(
                "GREEDY ALGORITHM - COMPARISON"
            );

            printf("\n");
            printf(
                "                    STEP %d / %d\n",
                i + 1,
                count
            );

            printSmallLine();


            /* Current best */

            printf("\nCURRENT BEST CANDIDATE\n");

            printSmallLine();

            printf("\n");

            printf(
                "Name    : %s\n",
                remaining[currentBest].name
            );

            printf(
                "Level   : %d\n",
                remaining[currentBest].emergencyLevel
            );

            printf(
                "Arrival : %04d\n",
                remaining[currentBest].arrivalTime
            );


            /* VS */

            printf("\n");
            printf("                         VS\n");
            printf("\n");


            /* Compared patient */

            printf("PATIENT BEING COMPARED\n");

            printSmallLine();

            printf("\n");

            printf(
                "Name    : %s\n",
                remaining[j].name
            );

            printf(
                "Level   : %d\n",
                remaining[j].emergencyLevel
            );

            printf(
                "Arrival : %04d\n",
                remaining[j].arrivalTime
            );

            printf("\n");
            printSmallLine();


            /* -------------------------------------------------
                    CASE 1: HIGHER PRIORITY
               ------------------------------------------------- */

            if (
                remaining[j].emergencyLevel <
                remaining[currentBest].emergencyLevel
            )
            {
                printf("\nDECISION\n");
                printf("--------\n");

                printf(
                    "%s has HIGHER emergency priority.\n",
                    remaining[j].name
                );

                printf("\n");

                printf(
                    "Level %d < Level %d\n",
                    remaining[j].emergencyLevel,
                    remaining[currentBest].emergencyLevel
                );

                printf("\nCURRENT BEST CHANGES:\n");

                printf(
                    "   %s\n",
                    remaining[currentBest].name
                );

                printf("       |\n");
                printf("       v\n");

                printf(
                    "   %s  <--- NEW BEST\n",
                    remaining[j].name
                );

                currentBest = j;
            }


            /* -------------------------------------------------
                    CASE 2: SAME EMERGENCY LEVEL
               ------------------------------------------------- */

            else if (
                remaining[j].emergencyLevel ==
                remaining[currentBest].emergencyLevel
            )
            {
                printf("\nDECISION\n");
                printf("--------\n");

                printf(
                    "Both patients have the SAME emergency level.\n"
                );

                printf("\n");

                printf(
                    "Tie-breaker activated:\n"
                );

                printf(
                    "Compare arrival times.\n"
                );

                printf("\n");

                printf(
                    "%s arrived at %04d\n",
                    remaining[currentBest].name,
                    remaining[currentBest].arrivalTime
                );

                printf(
                    "%s arrived at %04d\n",
                    remaining[j].name,
                    remaining[j].arrivalTime
                );


                if (
                    remaining[j].arrivalTime <
                    remaining[currentBest].arrivalTime
                )
                {
                    printf("\n");

                    printf(
                        "%s arrived EARLIER.\n",
                        remaining[j].name
                    );

                    printf("\nCURRENT BEST CHANGES:\n");

                    printf(
                        "   %s\n",
                        remaining[currentBest].name
                    );

                    printf("       |\n");
                    printf("       v\n");

                    printf(
                        "   %s  <--- NEW BEST\n",
                        remaining[j].name
                    );

                    currentBest = j;
                }
                else
                {
                    printf("\n");

                    printf(
                        "%s remains the better candidate.\n",
                        remaining[currentBest].name
                    );

                    printf(
                        "\nCURRENT BEST DOES NOT CHANGE.\n"
                    );
                }
            }


            /* -------------------------------------------------
                    CASE 3: CURRENT BEST STAYS
               ------------------------------------------------- */

            else
            {
                printf("\nDECISION\n");
                printf("--------\n");

                printf(
                    "%s has higher emergency priority.\n",
                    remaining[currentBest].name
                );

                printf(
                    "\nCURRENT BEST DOES NOT CHANGE.\n"
                );
            }


            /* -------------------------------------------------
                     CURRENT BEST AFTER COMPARISON
               ------------------------------------------------- */

            printf("\n");
            printSmallLine();

            printf(
                "CURRENT BEST AFTER COMPARISON\n"
            );

            printSmallLine();

            printf(
                ">>> %s\n",
                remaining[currentBest].name
            );

            printf(
                "    Level   : %d\n",
                remaining[currentBest].emergencyLevel
            );

            printf(
                "    Arrival : %04d\n",
                remaining[currentBest].arrivalTime
            );

            printf("\n");

            printf(
                "Press ENTER for the next comparison..."
            );

            {
                char input[10];

                fgets(
                    input,
                    sizeof(input),
                    stdin
                );
            }
        }


        /* -------------------------------------------------
                     ACTUAL SELECTION
           ------------------------------------------------- */

        /*
           All patients have now been compared.
           NOW the patient is officially selected.
        */

        treatmentOrder[i] =
            remaining[currentBest];


        clearScreen();

        showTitle(
            "GREEDY SELECTION COMPLETE"
        );

        printf("\n");

        printf(
            "             PATIENT SELECTED FOR TREATMENT\n"
        );

        printSmallLine();

        printf("\n");

        printf(
            "                 >>> %s <<<\n",
            remaining[currentBest].name
        );

        printf("\n");

        printf(
            "Emergency Level : %d (%s)\n",
            remaining[currentBest].emergencyLevel,
            getEmergencyName(
                remaining[currentBest].emergencyLevel
            )
        );

        printf(
            "Condition       : %s\n",
            getConditionName(
                remaining[currentBest].condition
            )
        );

        printf(
            "Arrival Time    : %04d\n",
            remaining[currentBest].arrivalTime
        );

        printf("\n");
        printSmallLine();

        printf(
            "WHY WAS THIS PATIENT SELECTED?\n"
        );

        printSmallLine();

        printf("\n");

        printf(
            "Every remaining patient was compared.\n"
        );

        printf(
            "This patient has the highest priority.\n"
        );

        printf("\n");

        printf("Therefore:\n");

        printf(
            ">>> %s is selected for treatment.\n",
            remaining[currentBest].name
        );


        /* -------------------------------------------------
                       TREATMENT ORDER
           ------------------------------------------------- */

        printf("\n");
        printSmallLine();

        printf(
            "TREATMENT ORDER SO FAR\n"
        );

        printSmallLine();

        for (j = 0; j <= i; j++)
        {
            printf(
                "%d. %-18s | Level %d | Arrival %04d\n",
                j + 1,
                treatmentOrder[j].name,
                treatmentOrder[j].emergencyLevel,
                treatmentOrder[j].arrivalTime
            );
        }


        /* -------------------------------------------------
                     REMOVE SELECTED PATIENT
           ------------------------------------------------- */

        remaining[currentBest] =
            remaining[remainingCount - 1];

        remainingCount--;


        if (remainingCount > 0)
        {
            printf("\n");
            printSmallLine();

            printf(
                "Selected patient removed from waiting list.\n"
            );

            printf(
                "Remaining patients: %d\n",
                remainingCount
            );

            printSmallLine();

            printf(
                "\nPress ENTER to start the next greedy step..."
            );

            {
                char input[10];

                fgets(
                    input,
                    sizeof(input),
                    stdin
                );
            }
        }
    }


    /* =====================================================
                       FINAL RESULT
       ===================================================== */

    clearScreen();

    showTitle(
        "GREEDY ALGORITHM - FINAL RESULT"
    );

    printf("\n");

    printf(
        "                  ALGORITHM COMPLETED\n"
    );

    printSmallLine();

    printf("\n");

    printf(
        "The algorithm selected patients one by one\n"
    );

    printf(
        "using the greedy priority rule.\n"
    );

    printf("\n");

    printf(
        "FINAL TREATMENT ORDER\n"
    );

    printSmallLine();


    for (i = 0; i < count; i++)
    {
        printf("\n");

        printf(
            " %d. %s\n",
            i + 1,
            treatmentOrder[i].name
        );

        printf(
            "     Condition       : %s\n",
            getConditionName(
                treatmentOrder[i].condition
            )
        );

        printf(
            "     Emergency Level : %d (%s)\n",
            treatmentOrder[i].emergencyLevel,
            getEmergencyName(
                treatmentOrder[i].emergencyLevel
            )
        );

        printf(
            "     Arrival Time    : %04d\n",
            treatmentOrder[i].arrivalTime
        );
    }


    printf("\n");
    printSmallLine();

    printf(
        "GREEDY RULE USED\n"
    );

    printf(
        "1. Lower emergency level = higher priority.\n"
    );

    printf(
        "2. Same level = earlier arrival first.\n"
    );

    pressEnter();
}


/* =========================================================
                    TREAT NEXT PATIENT
   ========================================================= */

void treatNextPatient(
    struct Patient patients[],
    int *count,
    int treatedPatients[],
    int *treatedCount)
{
    int selected;
    int i;


    clearScreen();

    showTitle(
        "TREAT NEXT PATIENT"
    );


    if (*count == 0)
    {
        printf("\nNo patients are currently waiting.\n");

        pressEnter();

        return;
    }


    selected = findNextPatient(
        patients,
        *count
    );


    printf("\n");
    printf(
        "              NEXT PATIENT FOR TREATMENT\n"
    );

    printSmallLine();

    printf("\n");

    printf(
        "Patient    : %s\n",
        patients[selected].name
    );

    printf(
        "Age        : %d\n",
        patients[selected].age
    );

    printf(
        "Condition  : %s\n",
        getConditionName(
            patients[selected].condition
        )
    );

    printf(
        "Level      : %d (%s)\n",
        patients[selected].emergencyLevel,
        getEmergencyName(
            patients[selected].emergencyLevel
        )
    );

    printf(
        "Arrival    : %04d\n",
        patients[selected].arrivalTime
    );

    printf("\n");
    printSmallLine();

    printf(
        "[SYSTEM] Patient selected using Greedy Algorithm.\n"
    );

    printf(
        "[SYSTEM] Patient is now being treated.\n"
    );


    /*
       Save emergency level for report.
    */

    if (*treatedCount < MAX_PATIENTS)
    {
        treatedPatients[*treatedCount] =
            patients[selected].emergencyLevel;

        (*treatedCount)++;
    }


    /*
       Remove patient from waiting list.
    */

    for (i = selected; i < *count - 1; i++)
    {
        patients[i] =
            patients[i + 1];
    }

    (*count)--;


    printf("\n");

    printf(
        "[SUCCESS] Patient treatment completed.\n"
    );

    printf(
        "Remaining Patients: %d\n",
        *count
    );

    pressEnter();
}


/* =========================================================
                       SEARCH PATIENT
   ========================================================= */

void searchPatient(
    struct Patient patients[],
    int count)
{
    char name[50];

    int i;
    int found = 0;


    clearScreen();

    showTitle(
        "SEARCH PATIENT"
    );


    if (count == 0)
    {
        printf("\nNo patients are waiting.\n");

        pressEnter();

        return;
    }


    readName(
        "\nEnter Patient Name: ",
        name,
        sizeof(name)
    );


    for (i = 0; i < count; i++)
    {
        if (
            strcmp(
                patients[i].name,
                name
            ) == 0
        )
        {
            found = 1;

            printf("\n");
            printSmallLine();

            printf(
                "                    PATIENT FOUND\n"
            );

            printSmallLine();

            printf("\n");

            printf(
                "Name       : %s\n",
                patients[i].name
            );

            printf(
                "Age        : %d\n",
                patients[i].age
            );

            printf(
                "Condition  : %s\n",
                getConditionName(
                    patients[i].condition
                )
            );

            printf(
                "Level      : %d (%s)\n",
                patients[i].emergencyLevel,
                getEmergencyName(
                    patients[i].emergencyLevel
                )
            );

            printf(
                "Arrival    : %04d\n",
                patients[i].arrivalTime
            );

            break;
        }
    }


    if (!found)
    {
        printf("\n");
        printSmallLine();

        printf(
            "[RESULT] Patient not found.\n"
        );

        printSmallLine();
    }


    pressEnter();
}


/* =========================================================
                    EMERGENCY DASHBOARD
   ========================================================= */

void dashboard(
    struct Patient patients[],
    int count)
{
    int i;

    int critical = 0;
    int serious = 0;
    int moderate = 0;
    int minor = 0;
    int nonUrgent = 0;

    int next;


    clearScreen();

    showTitle(
        "EMERGENCY DEPARTMENT DASHBOARD"
    );


    for (i = 0; i < count; i++)
    {
        switch (patients[i].emergencyLevel)
        {
            case 1:
                critical++;
                break;

            case 2:
                serious++;
                break;

            case 3:
                moderate++;
                break;

            case 4:
                minor++;
                break;

            case 5:
                nonUrgent++;
                break;
        }
    }


    printf("\n");
    printf(
        "                    PATIENT STATISTICS\n"
    );

    printSmallLine();

    printf("\n");

    printf(
        "   +----------------------+-------+\n"
    );

    printf(
        "   | Total Waiting        | %-5d |\n",
        count
    );

    printf(
        "   | Critical             | %-5d |\n",
        critical
    );

    printf(
        "   | Serious              | %-5d |\n",
        serious
    );

    printf(
        "   | Moderate             | %-5d |\n",
        moderate
    );

    printf(
        "   | Minor                | %-5d |\n",
        minor
    );

    printf(
        "   | Non-Urgent           | %-5d |\n",
        nonUrgent
    );

    printf(
        "   +----------------------+-------+\n"
    );


    if (count > 0)
    {
        next = findNextPatient(
            patients,
            count
        );

        printf("\n");
        printSmallLine();

        printf(
            "CURRENT HIGHEST PRIORITY\n"
        );

        printSmallLine();

        printf("\n");

        printf(
            "Patient    : %s\n",
            patients[next].name
        );

        printf(
            "Condition  : %s\n",
            getConditionName(
                patients[next].condition
            )
        );

        printf(
            "Level      : %d (%s)\n",
            patients[next].emergencyLevel,
            getEmergencyName(
                patients[next].emergencyLevel
            )
        );

        printf(
            "Arrival    : %04d\n",
            patients[next].arrivalTime
        );
    }


    pressEnter();
}


/* =========================================================
                       DAILY REPORT
   ========================================================= */

void dailyReport(
    int treatedPatients[],
    int treatedCount)
{
    int i;

    int critical = 0;
    int serious = 0;
    int moderate = 0;
    int minor = 0;
    int nonUrgent = 0;


    clearScreen();

    showTitle(
        "DAILY TREATMENT REPORT"
    );


    for (i = 0; i < treatedCount; i++)
    {
        switch (treatedPatients[i])
        {
            case 1:
                critical++;
                break;

            case 2:
                serious++;
                break;

            case 3:
                moderate++;
                break;

            case 4:
                minor++;
                break;

            case 5:
                nonUrgent++;
                break;
        }
    }


    printf("\n");

    printf(
        "Total Patients Treated: %d\n",
        treatedCount
    );


    printf("\n");
    printSmallLine();

    printf(
        "Treatment Summary\n"
    );

    printSmallLine();

    printf(
        "\nCritical      : %d\n",
        critical
    );

    printf(
        "Serious       : %d\n",
        serious
    );

    printf(
        "Moderate      : %d\n",
        moderate
    );

    printf(
        "Minor         : %d\n",
        minor
    );

    printf(
        "Non-Urgent    : %d\n",
        nonUrgent
    );


    pressEnter();
}


/* =========================================================
                    HOSPITAL SYSTEM
   ========================================================= */

void hospitalSystem(
    struct Patient patients[],
    int *patientCount,
    int treatedPatients[],
    int *treatedCount)
{
    int choice;


    while (1)
    {
        clearScreen();

        showTitle(
            "HOSPITAL EMERGENCY PRIORITY SYSTEM"
        );


        printf("\n");
        printf(
            "                    MAIN DASHBOARD\n"
        );

        printSmallLine();


        printf("\n");

        printf(
            "  +-----------------------------------------------+\n"
        );

        printf(
            "  |  1. Add New Patient                           |\n"
        );

        printf(
            "  |  2. View Waiting List                         |\n"
        );

        printf(
            "  |  3. View Treatment Priority                  |\n"
        );

        printf(
            "  |  4. VISUALIZE GREEDY ALGORITHM               |\n"
        );

        printf(
            "  |  5. Treat Next Patient                        |\n"
        );

        printf(
            "  |  6. Search Patient                            |\n"
        );

        printf(
            "  |  7. Emergency Dashboard                       |\n"
        );

        printf(
            "  |  8. Daily Treatment Report                    |\n"
        );

        printf(
            "  |  9. Logout                                    |\n"
        );

        printf(
            "  +-----------------------------------------------+\n"
        );


        printf("\n");

        printf(
            "Current Patients Waiting: %d\n",
            *patientCount
        );


        printf("\n");
        printSmallLine();


        choice = readInteger(
            "Enter your choice: "
        );


        switch (choice)
        {
            case 1:

                addPatient(
                    patients,
                    patientCount
                );

                break;


            case 2:

                displayPatients(
                    patients,
                    *patientCount
                );

                break;


            case 3:

                showTreatmentOrder(
                    patients,
                    *patientCount
                );

                break;


            case 4:

                visualizeGreedy(
                    patients,
                    *patientCount
                );

                break;


            case 5:

                treatNextPatient(
                    patients,
                    patientCount,
                    treatedPatients,
                    treatedCount
                );

                break;


            case 6:

                searchPatient(
                    patients,
                    *patientCount
                );

                break;


            case 7:

                dashboard(
                    patients,
                    *patientCount
                );

                break;


            case 8:

                dailyReport(
                    treatedPatients,
                    *treatedCount
                );

                break;


            case 9:

                clearScreen();

                showTitle(
                    "LOGOUT"
                );

                printf(
                    "\nYou have been logged out successfully.\n"
                );

                pressEnter();

                return;


            default:

                printf("\n");
                printf(
                    "[ERROR] Invalid menu choice.\n"
                );

                printf(
                    "Please enter a number from 1 to 9.\n"
                );

                pressEnter();
        }
    }
}


/* =========================================================
                           MAIN
   ========================================================= */

int main()
{
    struct Patient patients[MAX_PATIENTS];

    int treatedPatients[MAX_PATIENTS];

    int patientCount = 0;
    int treatedCount = 0;

    int result;


    /*
       Main program loop.
    */

    while (1)
    {
        result = adminPanel();


        /*
           Normal exit.
        */

        if (result == 0)
        {
            break;
        }


        /*
           Successful login.
        */

        if (result == 1)
        {
            hospitalSystem(
                patients,
                &patientCount,
                treatedPatients,
                &treatedCount
            );
        }


        /*
           Three failed login attempts.
        */

        if (result == -1)
        {
            break;
        }
    }


    return 0;
}
