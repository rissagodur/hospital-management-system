# hospital-management-system

import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;

// Custom Exception: Patient Not Found
class PatientNotFoundException extends Exception {
    public PatientNotFoundException(String msg) {
        super(msg);
    }
}

// Custom Exception: Duplicate Patient ID
class DuplicatePatientException extends Exception {
    public DuplicatePatientException(String msg) {
        super(msg);
    }
}

// Custom Exception: Invalid Patient Data
class InvalidPatientDataException extends Exception {
    public InvalidPatientDataException(String msg) {
        super(msg);
    }
}

// Patient Class
class Patient {
    int patientId;
    String patientName;
    int age;
    String disease;
    String doctorName;
    double consultationFees;

    // Parameterized Constructor
    Patient(int patientId, String patientName, int age,
            String disease, String doctorName, double consultationFees) {

        this.patientId = patientId;
        this.patientName = patientName;
        this.age = age;
        this.disease = disease;
        this.doctorName = doctorName;
        this.consultationFees = consultationFees;
    }

    // Display Patient Details
    void displayPatient() {
        System.out.println("Patient ID: " + patientId);
        System.out.println("Patient Name: " + patientName);
        System.out.println("Age: " + age);
        System.out.println("Disease: " + disease);
        System.out.println("Doctor Name: " + doctorName);
        System.out.println("Consultation Fees: " + consultationFees);
        System.out.println("--------------------------------");
    }
}

// Main Class
public class HospitalManagementSystem {

    static HashMap<Integer, Patient> patients = new HashMap<>();
    static Scanner sc = new Scanner(System.in);

    // Validate Age and Fees
    static void validateData(int age, double fees)
            throws InvalidPatientDataException {

        if (age <= 0 || age > 120) {
            throw new InvalidPatientDataException(
                "Age must be between 1 and 120.");
        }

        if (fees < 0) {
            throw new InvalidPatientDataException(
                "Consultation fees cannot be negative.");
        }
    }

    // Register Patient
    static void registerPatient() {
        try {
            System.out.print("Enter Patient ID: ");
            int id = sc.nextInt();
            sc.nextLine();

            if (patients.containsKey(id)) {
                throw new DuplicatePatientException(
                    "Patient ID already exists!");
            }

            System.out.print("Enter Patient Name: ");
            String name = sc.nextLine();

            System.out.print("Enter Age: ");
            int age = sc.nextInt();
            sc.nextLine();

            System.out.print("Enter Disease: ");
            String disease = sc.nextLine();

            System.out.print("Enter Doctor Name: ");
            String doctor = sc.nextLine();

            System.out.print("Enter Consultation Fees: ");
            double fees = sc.nextDouble();

            validateData(age, fees);

            Patient p = new Patient(id, name, age,
                    disease, doctor, fees);

            patients.put(id, p);

            System.out.println("Patient Registered Successfully!");

        } catch (DuplicatePatientException |
                 InvalidPatientDataException e) {

            System.out.println("Error: " + e.getMessage());

        } catch (Exception e) {

            System.out.println("Invalid Input!");
            sc.nextLine();
        }
    }

    // Display All Patients
    static void displayAllPatients() {

        if (patients.isEmpty()) {
            System.out.println("No Patients Registered.");
            return;
        }

        for (Patient p : patients.values()) {
            p.displayPatient();
        }
    }

    // Search Patient by ID
    static void searchPatient() {
        try {
            System.out.print("Enter Patient ID to Search: ");
            int id = sc.nextInt();

            Patient p = patients.get(id);

            if (p == null) {
                throw new PatientNotFoundException(
                    "Patient ID Not Found!");
            }

            p.displayPatient();

        } catch (PatientNotFoundException e) {

            System.out.println("Error: " + e.getMessage());

        } catch (Exception e) {

            System.out.println("Invalid Input!");
            sc.nextLine();
        }
    }

    // Update Patient Details
    static void updatePatient() {
        try {
            System.out.print("Enter Patient ID to Update: ");
            int id = sc.nextInt();
            sc.nextLine();

            Patient p = patients.get(id);

            if (p == null) {
                throw new PatientNotFoundException(
                    "Patient ID Not Found!");
            }

            System.out.print("Enter New Patient Name: ");
            String name = sc.nextLine();

            System.out.print("Enter New Age: ");
            int age = sc.nextInt();
            sc.nextLine();

            System.out.print("Enter New Disease: ");
            String disease = sc.nextLine();

            System.out.print("Enter New Doctor Name: ");
            String doctor = sc.nextLine();

            System.out.print("Enter New Consultation Fees: ");
            double fees = sc.nextDouble();

            validateData(age, fees);

            p.patientName = name;
            p.age = age;
            p.disease = disease;
            p.doctorName = doctor;
            p.consultationFees = fees;

            System.out.println("Patient Updated Successfully!");

        } catch (PatientNotFoundException |
                 InvalidPatientDataException e) {

            System.out.println("Error: " + e.getMessage());

        } catch (Exception e) {

            System.out.println("Invalid Input!");
            sc.nextLine();
        }
    }

    // Delete Patient
    static void deletePatient() {
        try {
            System.out.print("Enter Patient ID to Delete: ");
            int id = sc.nextInt();

            if (!patients.containsKey(id)) {
                throw new PatientNotFoundException(
                    "Patient ID Not Found!");
            }

            patients.remove(id);

            System.out.println("Patient Deleted Successfully!");

        } catch (PatientNotFoundException e) {

            System.out.println("Error: " + e.getMessage());

        } catch (Exception e) {

            System.out.println("Invalid Input!");
            sc.nextLine();
        }
    }

    // Search Patients by Disease
    static void searchByDisease() {

        sc.nextLine();

        System.out.print("Enter Disease to Search: ");
        String disease = sc.nextLine();

        boolean found = false;

        for (Patient p : patients.values()) {

            if (p.disease.equalsIgnoreCase(disease)) {
                p.displayPatient();
                found = true;
            }
        }

        if (!found) {
            System.out.println(
                "No Patients Found with this Disease.");
        }
    }

    // Main Method
    public static void main(String[] args) {

        int choice;

        do {
            System.out.println("\n===== HOSPITAL MANAGEMENT SYSTEM =====");
            System.out.println("1. Register Patient");
            System.out.println("2. Display All Patients");
            System.out.println("3. Search Patient by ID");
            System.out.println("4. Update Patient Details");
            System.out.println("5. Delete Patient");
            System.out.println("6. Search Patients by Disease");
            System.out.println("7. Exit");

            System.out.print("Enter Your Choice: ");
            choice = sc.nextInt();

            switch (choice) {

                case 1:
                    registerPatient();
                    break;

                case 2:
                    displayAllPatients();
                    break;

                case 3:
                    searchPatient();
                    break;

                case 4:
                    updatePatient();
                    break;

                case 5:
                    deletePatient();
                    break;

                case 6:
                    searchByDisease();
                    break;

                case 7:
                    System.out.println(
                        "Thank You for Using Hospital Management System!");
                    break;

                default:
                    System.out.println("Invalid Choice!");
            }

        } while (choice != 7);

        sc.close();
    }
}
