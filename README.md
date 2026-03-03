// file 1

from pathlib import Path

class AcademicManagementSystem:
    def __init__(self, directory_path):
        # Store directory path
        self.directory = Path(directory_path)
        
        # Create directory if it does not exist
        self.directory.mkdir(parents=True, exist_ok=True)
        
        # Define file path
        self.file_path = self.directory / "students.txt"

    def store_student_info(self, reg_no, name, level):
        # Open file in append mode
        with self.file_path.open("a", encoding="utf-8") as file:
            file.write(f"RegNo: {reg_no}\n")
            file.write(f"Name: {name}\n")
            file.write(f"Level: {level}\n")
            file.write("------------------\n")

    def read_student_info(self):
        # Check if file exists
        if self.file_path.exists():
            with self.file_path.open("r", encoding="utf-8") as file:
                content = file.read()
                print("📚 Stored Student Records:\n")
                print(content)
        else:
            print("No student records found.")





   //file 2


from academic_management import AcademicManagementSystem

# Create object and pass directory path
system = AcademicManagementSystem("student_data")

# Store at least two students
system.store_student_info("2024001", "John Doe", "Level 5")
system.store_student_info("2024002", "Jane Smith", "Level 6")

# Display all stored records
system.read_student_info()
   
