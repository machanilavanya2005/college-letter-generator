import java.util.Scanner;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

public class CollegeLetterGeneratorSystem {

    private static final Scanner scanner = new Scanner(System.in);
    private static final String TODAY_DATE = LocalDate.now().format(DateTimeFormatter.ofPattern("dd MMMM yyyy"));

    public static void main(String[] args) {
        while (true) {
            System.out.println("\n==============================================");
            System.out.println("      COLLEGE FORMAL LETTER GENERATOR         ");
            System.out.println("==============================================");
            System.out.println("1. Internet / Wi-Fi Access Application");
            System.out.println("2. Leave Application (Going Home)");
            System.out.println("3. Bonafide Certificate Request");
            System.out.println("4. Exit");
            System.out.print("Select the type of letter you want to generate (1-4): ");

            int choice = 0;
            try {
                choice = Integer.parseInt(scanner.nextLine());
            } catch (NumberFormatException e) {
                System.out.println("Invalid input! Please enter a number between 1 and 4.");
                continue;
            }

            switch (choice) {
                case 1 -> generateInternetLetter();
                case 2 -> generateLeaveLetter();
                case 3 -> generateBonafideLetter();
                case 4 -> {
                    System.out.println("Exiting System. Good luck with your applications!");
                    scanner.close();
                    return;
                }
                default -> System.out.println("Invalid choice! Please select an option from 1 to 4.");
            }
        }
    }

    // Common helper to gather standard student details
    private static StudentDetails getCommonDetails() {
        System.out.println("\n--- Enter Your Personal Information ---");
        System.out.print("Full Name: ");
        String name = scanner.nextLine();

        System.out.print("Roll No / Student ID: ");
        String rollNo = scanner.nextLine();

        System.out.print("Department & Year (e.g., CSE 3rd Year): ");
        String department = scanner.nextLine();

        return new StudentDetails(name, rollNo, department);
    }

    // 1. Generate Internet / Wi-Fi Access Request
    private static void generateInternetLetter() {
        StudentDetails student = getCommonDetails();

        System.out.print("MAC Address (e.g., AA:BB:CC:DD:EE:FF): ");
        String macAddress = scanner.nextLine();

        System.out.print("Hostel Block / Room No (or 'Day Scholar'): ");
        String location = scanner.nextLine();

        String letter = """
                --------------------------------------------------------------------------------
                Date: %s

                To,
                The Network Administrator / Head of IT Cell,
                [Insert College Name],
                [Insert Campus Address].

                Subject: Request for Campus Internet / Wi-Fi Access Connection

                Respected Sir/Madam,

                I am writing to formally request network and internet access for my personal laptop 
                for academic and research purposes. I am currently enrolled in %s under Roll No. %s.

                Details for Network Registration:
                - Student Name    : %s
                - Department/Year : %s
                - Roll Number     : %s
                - MAC Address     : %s
                - Room / Location : %s

                Access to the campus network is essential for me to complete my coursework and research 
                projects. I assure you that I will adhere to all internet usage policies set by the institution.

                Kindly approve my request and register my device on the campus network at your earliest.

                Thanking you.

                Yours sincerely,

                %s
                Roll No: %s
                --------------------------------------------------------------------------------
                """.formatted(TODAY_DATE, student.department, student.rollNo, 
                              student.name, student.department, student.rollNo, 
                              macAddress, location, student.name, student.rollNo);

        printGeneratedLetter(letter);
    }

    // 2. Generate Leave Application (Going Home)
    private static void generateLeaveLetter() {
        StudentDetails student = getCommonDetails();

        System.out.print("Reason for going home: ");
        String reason = scanner.nextLine();

        System.out.print("Leave Start Date (e.g., 20 Aug 2026): ");
        String startDate = scanner.nextLine();

        System.out.print("Leave End Date (e.g., 25 Aug 2026): ");
        String endDate = scanner.nextLine();

        System.out.print("Hostel / Room No: ");
        String roomNo = scanner.nextLine();

        String letter = """
                --------------------------------------------------------------------------------
                Date: %s

                To,
                The Head of Department / Hostel Warden,
                [Insert Department / Hostel Name],
                [Insert College Name].

                Subject: Application for Leave to Travel Home

                Respected Sir/Madam,

                I am writing to request permission to leave the college campus and travel home due to %s.

                I request leave from %s to %s. I will resume my classes and return to the campus 
                on the day following my leave completion. I will ensure that I cover any academic 
                work missed during my absence.

                Leave Details:
                - Student Name    : %s
                - Department/Year : %s
                - Roll Number     : %s
                - Room / Block No : %s

                Kindly grant me leave for the specified dates and issue the necessary gate pass.

                Thanking you.

                Yours sincerely,

                %s
                Roll No: %s
                --------------------------------------------------------------------------------
                """.formatted(TODAY_DATE, reason, startDate, endDate, 
                              student.name, student.department, student.rollNo, 
                              roomNo, student.name, student.rollNo);

        printGeneratedLetter(letter);
    }

    // 3. Generate Bonafide Certificate Request
    private static void generateBonafideLetter() {
        StudentDetails student = getCommonDetails();

        System.out.print("Purpose of Certificate (e.g., Bus Pass, Bank Account, Passport): ");
        String purpose = scanner.nextLine();

        String letter = """
                --------------------------------------------------------------------------------
                Date: %s

                To,
                The Principal / Dean of Academic Affairs,
                [Insert College Name],
                [Insert Campus Address].

                Subject: Request for Issuance of Bonafide Certificate

                Respected Sir/Madam,

                I am a bona fide student of this institution, currently studying in %s with Roll No. %s. 

                I require a Bonafide Certificate from the college for the purpose of %s.

                Kindly issue me a Bonafide Certificate at your earliest convenience so that I may proceed 
                with my application.

                Thanking you.

                Yours sincerely,

                %s
                Roll No: %s
                Department: %s
                --------------------------------------------------------------------------------
                """.formatted(TODAY_DATE, student.department, student.rollNo, purpose, 
                              student.name, student.rollNo, student.department);

        printGeneratedLetter(letter);
    }

    private static void printGeneratedLetter(String letter) {
        System.out.println("\n======== YOUR GENERATED FORMAL LETTER ========\n");
        System.out.println(letter);
        System.out.println("================================================");
    }

    // Simple record (or data class) to avoid repetition of basic fields
    private record StudentDetails(String name, String rollNo, String department) {}
}
