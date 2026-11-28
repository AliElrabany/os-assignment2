 CSE233 Assignment 2
Description
This project includes three C examples from CSE233 Lab 5. They show how to create a child process with fork(), link two C files, and check which shared libraries a program needs.

 Requirements
 Ubuntu
 GCC
 Make

Installation
On Ubuntu, install GCC and Make with these commands:

bash
sudo apt update
sudo apt install build-essential


 Usage

Open a terminal in the project folder and build all three programs:

bash
make


Run the programs:
bash
/process_creation
/output_program
/simple_program


To see the shared libraries used by `simple_program`, run:

```bash
ldd ./simple_program
```

## License

See the [LICENSE](LICENSE) file for details.
