## For Ubuntu & Linux
- sudo apt update && sudo apt upgrade -y
- sudo add-apt-repository ppa:deadsnakes/ppa
- sudo apt install python3.10
- python3.10 --version

OR
- After Step 1 & 2, Refer to this video https://www.youtube.com/watch?v=7H-DcdSmV0U
- python3.10 -m pip install virtualenv
- which python3.10 -> To get the location for the python version
- python3.10 -m virtualenv --python=<python_version_location> <env_name>
- Activate environment
- pip install -r requirements.txt