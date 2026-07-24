# Number-Guessing-Game
#include <iostream>
#include <cstdlib>
#include <ctime>

using namespace std;

int main()
{
    int secretNumber, guess, attempts = 0;

    // Generate a random number between 1 and 100
    srand(time(0));
    secretNumber = rand() % 100 + 1;

    cout << "=====================================\n";
    cout << "      NUMBER GUESSING GAME\n";
    cout << "=====================================\n";
    cout << "I have selected a number between 1 and 100.\n";
    cout << "Can you guess it?\n\n";

    do
    {
        cout << "Enter your guess: ";
        cin >> guess;
        attempts++;

        if (guess > secretNumber)
        {
            cout << "Too High! Try Again.\n\n";
        }
        else if (guess < secretNumber)
        {
            cout << "Too Low! Try Again.\n\n";
        }
        else
        {
            cout << "\nCongratulations! You guessed the correct number.\n";
            cout << "Number = " << secretNumber << endl;
            cout << "Total Attempts = " << attempts << endl;
        }

    } while (guess != secretNumber);

    cout << "\nThank you for playing!\n";

    return 0;
}
