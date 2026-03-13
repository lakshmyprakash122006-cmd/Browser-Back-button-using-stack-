# Browser-Back-button-using-stack-
Data structure practical program 
# Browser Back Navigation using Stack

class Node:
    def __init__(self, page):
        self.page = page
        self.next = None

top = None

def visit_page():
    global top
    page = input("Enter page name: ")
    newnode = Node(page)
    newnode.next = top
    top = newnode
    print("Visited:", page)

def back():
    global top
    if top is None:
        print("No pages to go back")
    else:
        print("Going back from:", top.page)
        top = top.next

def show_pages():
    temp = top
    print("Visited pages:")
    while temp:
        print(temp.page)
        temp = temp.next

while True:
    print("\n1.Visit Page 2.Back 3.Show Pages 4.Exit")
    ch = int(input("Enter choice: "))

    if ch == 1:
        visit_page()
    elif ch == 2:
        back()
    elif ch == 3:
        show_pages()
    elif ch == 4:
        break
    else:
        print("Invalid choice")
  output:
  1.Visit Page 2.Back 3.Show Pages 4.Exit
Enter choice: 1
Enter page name: Google
Visited: Google

Enter choice: 1
Enter page name: YouTube
Visited: YouTube

Enter choice: 2
Going back from: YouTube
