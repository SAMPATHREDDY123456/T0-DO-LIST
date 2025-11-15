Here is a clean and simple Python To-Do List Application (command-line based).
It includes all core features: add, view, update, delete, and mark tasks as done.


---

✅ Python To-Do List Application (Beginner Friendly)

# To-Do List Application in Python

todo_list = []

def show_menu():
    print("\n===== TO-DO LIST MENU =====")
    print("1. View Tasks")
    print("2. Add Task")
    print("3. Update Task")
    print("4. Delete Task")
    print("5. Mark Task as Completed")
    print("6. Exit")

def view_tasks():
    print("\n----- Your Tasks -----")
    if not todo_list:
        print("No tasks found!")
    else:
        for i, task in enumerate(todo_list, 1):
            status = "✔" if task['completed'] else "✖"
            print(f"{i}. {task['task']} [{status}]")

def add_task():
    task = input("Enter new task: ")
    todo_list.append({"task": task, "completed": False})
    print("Task added!")

def update_task():
    view_tasks()
    task_no = int(input("Enter task number to update: "))
    if 1 <= task_no <= len(todo_list):
        new_task = input("Enter updated task name: ")
        todo_list[task_no - 1]['task'] = new_task
        print("Task updated!")
    else:
        print("Invalid task number!")

def delete_task():
    view_tasks()
    task_no = int(input("Enter task number to delete: "))
    if 1 <= task_no <= len(todo_list):
        todo_list.pop(task_no - 1)
        print("Task removed!")
    else:
        print("Invalid task number!")

def mark_completed():
    view_tasks()
    task_no = int(input("Enter task number to mark as completed: "))
    if 1 <= task_no <= len(todo_list):
        todo_list[task_no - 1]['completed'] = True
        print("Task marked as completed!")
    else:
        print("Invalid task number!")

# Main loop
while True:
    show_menu()
    choice = input("Choose an option (1-6): ")

    if choice == '1':
        view_tasks()
    elif choice == '2':
        add_task()
    elif choice == '3':
        update_task()
    elif choice == '4':
        delete_task()
    elif choice == '5':
        mark_completed()
    elif choice == '6':
        print("Exiting To-Do List... Goodbye!")
        break
    else:
        print("Invalid choice! Please try again.")


---

✅ Features Included

✔ Add tasks
✔ View all tasks
✔ Update tasks
✔ Delete tasks
✔ Mark as completed
✔ Easy command-line menu


---

If you want, I can also create:

👉 GUI version using Tkinter
👉 File-saving version (stores tasks permanently)
👉 Advanced version with deadlines & categories

Just tell me!
