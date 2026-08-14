# Library-management-system-

The Library Management System is a C program that helps manage library books and members. It allows the user to add books, search for books, issue books, return books, and display available books, making library management simple and efficient.
#include <stdio.h>
#include <string.h>

struct Book {
    int id;
    char title[50];
    char author[50];
    int issued;
};

int main() {
    struct Book books[100];
    int count = 0, choice, id, i, found;

    while (1) {
        printf("\n===== Library Management System =====\n");
        printf("1. Add Book\n");
        printf("2. Display Books\n");
        printf("3. Search Book\n");
        printf("4. Issue Book\n");
        printf("5. Return Book\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter Book ID: ");
                scanf("%d", &books[count].id);

                printf("Enter Book Title: ");
                scanf(" %[^\n]", books[count].title);

                printf("Enter Author Name: ");
                scanf(" %[^\n]", books[count].author);

                books[count].issued = 0;
                count++;
                printf("Book added successfully!\n");
                break;

            case 2:
                if (count == 0) {
                    printf("No books available.\n");
                } else {
                    printf("\nBook List:\n");
                    for (i = 0; i < count; i++) {
                        printf("ID: %d\n", books[i].id);
                        printf("Title: %s\n", books[i].title);
                        printf("Author: %s\n", books[i].author);
                        printf("Status: %s\n\n",
                               books[i].issued ? "Issued" : "Available");
                    }
                }
                break;

            case 3:
                printf("Enter Book ID to Search: ");
                scanf("%d", &id);
                found = 0;
                for (i = 0; i < count; i++) {
                    if (books[i].id == id) {
                        printf("\nBook Found!\n");
                        printf("Title: %s\n", books[i].title);
                        printf("Author: %s\n", books[i].author);
                        printf("Status: %s\n",
                               books[i].issued ? "Issued" : "Available");
                        found = 1;
                        break;
                    }
                }
                if (!found)
                    printf("Book not found!\n");
                break;

            case 4:
                printf("Enter Book ID to Issue: ");
                scanf("%d", &id);
                found = 0;
                for (i = 0; i < count; i++) {
                    if (books[i].id == id) {
                        if (books[i].issued == 0) {
                            books[i].issued = 1;
                            printf("Book issued successfully!\n");
                        } else {
                            printf("Book is already issued.\n");
                        }
                        found = 1;
                        break;
                    }
                }
                if (!found)
                    printf("Book not found!\n");
                break;

            case 5:
                printf("Enter Book ID to Return: ");
                scanf("%d", &id);
                found = 0;
                for (i = 0; i < count; i++) {
                    if (books[i].id == id) {
                        if (books[i].issued == 1) {
                            books[i].issued = 0;
                            printf("Book returned successfully!\n");
                        } else {
                            printf("Book is already available.\n");
                        }
                        found = 1;
                        break;
                    }
                }
                if (!found)
                    printf("Book not found!\n");
                break;

            case 6:
                printf("Thank you for using Library Management System.\n");

               
