# Python Coding Standards  

## 1. Naming Conventions  

### 1.1 Variables  
- We will be using **snake_case** conventions, and the first letter will be lowercase.  
- **Example**: `user_name`, `user_id`, `user_age`.  
<img width="550" alt="image" src="https://github.com/user-attachments/assets/cd912def-69fb-4a92-9f51-8aa950b527cc" />

### 1.2 Functions and Methods  
- We will be using **snake_case** conventions for function and method names.  
- **Example**: `get_name()`, `check_salary()`.  
<img width="550" alt="image" src="https://github.com/user-attachments/assets/254a83aa-628a-4721-91e4-0dacdd5dc686" />

### 1.3 Classes  
- We will be using the **PascalCase** convention.  
- **Example**: `UserProfile`, `CustomerDetails`.  
<img width="428" alt="image" src="https://github.com/user-attachments/assets/fa654be5-80f6-48e5-ab96-ecc067130d64" />

### 1.4 Constants  
- We will use **ALL_UPPERCASE** for constants.  
- **Example**: `PI_VALUE`, `MAX_ATTEMPTS`.  
<img width="387" alt="image" src="https://github.com/user-attachments/assets/15c60914-5e21-403d-9d1f-5fd5b029f582" />

### 1.5 Additional Naming Guidelines  
- Avoid names that are too long.  
- **Packages and module names** should be lowercase. When multiple words are needed, separate them with underscores, but single-word names are preferable.  
- Use the `is_` prefix for all **Boolean variables or functions**.  
<img width="398" alt="image" src="https://github.com/user-attachments/assets/aa586788-4bfb-46c7-b3d6-7abaaeda3c52" />

---

## 2. Code Layout  

### 2.1 Indentation  
- We will use **4 spaces per indentation**, and we have to avoid tabs.  

### 2.2 Line Length  
- We will limit all lines to a maximum of **79 characters**.  

### 2.3 Spacing Rules  
- We will use **two blank lines** before **top-level functions and classes**.  
- We will surround **method definitions inside a class** with a **single blank line**.  
- We will **avoid extra spaces** inside parentheses, brackets, or braces.  
- We will **avoid extra spaces** between a trailing comma and a closing parenthesis.  
- We will **avoid extra spaces** immediately before a comma, semicolon, or colon.  

### 2.4 Example of Proper Formatting  

```python
class UserProfile:
    """A class representing a user's profile."""

    def __init__(self, user_name, user_age):
        self.user_name = user_name
        self.user_age = user_age

    def get_user_info(self):
        """Returns user information."""
        return f"Name: {self.user_name}, Age: {self.user_age}"
