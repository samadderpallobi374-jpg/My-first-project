# My-first project 
import java.util.Scanner;

class Book {
    int id;
    String title;
    String author;
    boolean isAvailable;

    Book(int id, String title, String author) {
        this.id = id;
        this.title = title;
        this.author = author;
        this.isAvailable = true;
    }
}

public class Main {   // ← এখানে নাম বদলানো হলো
    static Book[] books = new Book[100]; // max 100 books
    static int count = 0; // number of books
    static Scanner sc = new Scanner(System.in);

    public static void main(String[] args) {
        int choice;
        do {
            createBoard("Library Management System");
            showMenu();
            choice = sc.nextInt();
            sc.nextLine(); // consume newline
            switch(choice) {
                case 1: addBook(); break;
                case 2: searchBook(); break;
                case 3: borrowBook(); break;
                case 4: returnBook(); break;
                case 5: displayBooks(); break;
                case 6: System.out.println("Exiting system..."); break;
                default: System.out.println("Invalid choice! Try again.");
            }
        } while(choice != 6);
    }

    static void createBoard(String title) {
        int length = title.length() + 6;
        for(int i=0;i<length;i++) System.out.print("*");
        System.out.println();
        System.out.println("*  " + title + "  *");
        for(int i=0;i<length;i++) System.out.print("*");
        System.out.println("\n");
    }

    static void showMenu() {
        System.out.println("1. Add Book");
        System.out.println("2. Search Book");
        System.out.println("3. Borrow Book");
        System.out.println("4. Return Book");
        System.out.println("5. Display All Books");
        System.out.println("6. Exit");
        System.out.print("Enter your choice: ");
    }

    static void addBook() {
        if(count >= books.length) {
            System.out.println("Library is full!");
            return;
        }
        System.out.print("Enter Book ID: ");
        int id = sc.nextInt();
        sc.nextLine();
        System.out.print("Enter Book Title: ");
        String title = sc.nextLine();
        System.out.print("Enter Author Name: ");
        String author = sc.nextLine();

        for(int i=0;i<count;i++) {
            if(books[i].id == id) {
                System.out.println("Book ID already exists!");
                return;
            }
        }
        books[count++] = new Book(id, title, author);
        System.out.println("Book added successfully!");
    }

    static void searchBook() {
        System.out.print("Enter Book ID or Title: ");
        String input = sc.nextLine();
        boolean found = false;
        for(int i=0;i<count;i++) {
            if(String.valueOf(books[i].id).equals(input) || books[i].title.equalsIgnoreCase(input)) {
                System.out.println("Book ID: " + books[i].id + ", Title: " + books[i].title + ", Author: " + books[i].author + ", Available: " + books[i].isAvailable);
                found = true;
            }
        }
        if(!found) System.out.println("Book not found!");
    }

    static void borrowBook() {
        System.out.print("Enter Book ID to borrow: ");
        int id = sc.nextInt();
        sc.nextLine();
        for(int i=0;i<count;i++) {
            if(books[i].id == id) {
                if(books[i].isAvailable) {
                    books[i].isAvailable = false;
                    System.out.println("Book borrowed successfully!");
                } else {
                    System.out.println("Book is not available.");
                }
                return;
            }
        }
        System.out.println("Book ID not found.");
    }

    static void returnBook() {
        System.out.print("Enter Book ID to return: ");
        int id = sc.nextInt();
        sc.nextLine();
        for(int i=0;i<count;i++) {
            if(books[i].id == id) {
                if(!books[i].isAvailable) {
                    books[i].isAvailable = true;
                    System.out.println("Book returned successfully!");
                } else {
                    System.out.println("This book was not borrowed.");
                }
                return;
            }
        }
        System.out.println("Book ID not found.");
    }

    static void displayBooks() {
        if(count == 0) {
            System.out.println("No books in the library.");
            return;
        }
        System.out.println("\n--- List of Books ---");
        for(int i=0;i<count;i++) {
            System.out.println("Book ID: " + books[i].id + ", Title: " + books[i].title + ", Author: " + books[i].author + ", Available: " + books[i].isAvailable);
        }
    }
}

