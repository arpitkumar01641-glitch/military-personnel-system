# military-personnel-system
based on defence system
import java.util.*;

class Soldier {
    int id;
    String name;
    String rank;
    String unit;
    int yearsOfService;

    Soldier(int id, String name, String rank, String unit, int yearsOfService) {
        this.id = id;
        this.name = name;
        this.rank = rank;
        this.unit = unit;
        this.yearsOfService = yearsOfService;
    }

    void display() {
        System.out.println("ID: " + id + " | Name: " + name + " | Rank: " + rank
                + " | Unit: " + unit + " | Years of Service: " + yearsOfService);
    }
}

public class MilitaryPersonnelSystem {
    static List<Soldier> soldiers = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);
    static int nextId = 1;

    public static void main(String[] args) {
        int choice;
        do {
            printMenu();
            choice = Integer.parseInt(sc.nextLine());
            switch (choice) {
                case 1 -> addSoldier();
                case 2 -> displayAll();
                case 3 -> searchByRank();
                case 4 -> promoteSoldier();
                case 5 -> removeSoldier();
                case 0 -> System.out.println("Exiting... Jai Hind!");
                default -> System.out.println("Invalid choice.");
            }
        } while (choice != 0);
    }

    static void printMenu() {
        System.out.println("\n===== MILITARY PERSONNEL MANAGEMENT SYSTEM =====");
        System.out.println("1. Add Soldier");
        System.out.println("2. Display All Soldiers");
        System.out.println("3. Search by Rank");
        System.out.println("4. Promote Soldier");
        System.out.println("5. Remove Soldier");
        System.out.println("0. Exit");
        System.out.print("Enter choice: ");
    }

    static void addSoldier() {
        System.out.print("Enter Name: ");
        String name = sc.nextLine();
        System.out.print("Enter Rank: ");
        String rank = sc.nextLine();
        System.out.print("Enter Unit: ");
        String unit = sc.nextLine();
        System.out.print("Enter Years of Service: ");
        int years = Integer.parseInt(sc.nextLine());

        soldiers.add(new Soldier(nextId++, name, rank, unit, years));
        System.out.println("Soldier added successfully.");
    }

    static void displayAll() {
        if (soldiers.isEmpty()) {
            System.out.println("No records found.");
            return;
        }
        for (Soldier s : soldiers) s.display();
    }

    static void searchByRank() {
        System.out.print("Enter Rank to search: ");
        String rank = sc.nextLine();
        boolean found = false;
        for (Soldier s : soldiers) {
            if (s.rank.equalsIgnoreCase(rank)) {
                s.display();
                found = true;
            }
        }
        if (!found) System.out.println("No soldier found with rank: " + rank);
    }

    static void promoteSoldier() {
        System.out.print("Enter ID of soldier to promote: ");
        int id = Integer.parseInt(sc.nextLine());
        for (Soldier s : soldiers) {
            if (s.id == id) {
                System.out.print("Enter new rank: ");
                s.rank = sc.nextLine();
                System.out.println("Soldier promoted successfully.");
                return;
            }
        }
        System.out.println("Soldier ID not found.");
    }

    static void removeSoldier() {
        System.out.print("Enter ID of soldier to remove: ");
        int id = Integer.parseInt(sc.nextLine());
        soldiers.removeIf(s -> s.id == id);
        System.out.println("Soldier removed (if existed).");
    }
}
