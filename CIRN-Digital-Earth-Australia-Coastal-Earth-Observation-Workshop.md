# DEA Sandbox

We will be using the [Digital Earth Australia Sandbox](https://knowledge.dea.ga.gov.au/guides/setup/Sandbox/sandbox/) analysis environment for this workshop. The DEA Sandbox is an interactive Python-based coding environment with access to petabytes of satellite data across Australia and pre-installed scientific Python packages for EO analysis.

1. Please follow the guide here to **register for the DEA Sandbox** before the Tuesday morning workshop:
https://knowledge.dea.ga.gov.au/guides/setup/Sandbox/sandbox/#register

![](https://knowledge.dea.ga.gov.au/_images/sandbox_signup.jpg)

> [!IMPORTANT]
> Once you have registered, **email <a href="mailto:Robbi.BishopTaylor@ga.gov.au">Robbi.BishopTaylor@ga.gov.au</a> if you would like to be granted access to larger 120 gb RAM, 16 CPUs resources during the workshop!** 
> * Additional Sandbox resources are provided for the purposes of this workshop for a period of six weeks
> * After six weeks (30th November 2024), access will revert to the default provisions
> * When you have finished using the DEA Sandbox, **please shut down your server** by clicking the `File` menu, then `Hub control panel` then `Stop my server`.
<br>

## Getting started with `eo-tides`

1. Log into the DEA Sandbox (https://app.sandbox.dea.ga.gov.au/):

![image](https://github.com/user-attachments/assets/4301cf0e-f073-4ad9-a259-9dd0d151709b)

2. Start up a server - select "4XL environment for coastal modelling workshop" if you emailed about extra access; otherwise "Default Environment":

<img src="https://github.com/user-attachments/assets/736248ec-9be0-481c-8b5b-e9394c052517" width="500">
<br>
<br>

3. Press "Start" and wait for your server to launch. **This may take several minutes.**

<img src="https://github.com/user-attachments/assets/0701a607-ba10-4cae-9438-85d5e9581e7b" width="500">
<br>
<br>

4. After a few minutes, your Sandbox will launch and you should see the screen below. On the left is a file browser that you can use to navigate the Sandbox. On the right is a window where we will run interactive "Jupyter Notebook" code examples ([for more information, see here](https://knowledge.dea.ga.gov.au/guides/setup/Sandbox/sandbox/#navigate)).

![image](https://github.com/user-attachments/assets/bcebf9c1-d9eb-43bf-a272-5ab4ccef1ea3)

5. On the top-left, you will see a **blue "New launcher" button**. Click this, and then click **"Start a new terminal session"**

![image](https://github.com/user-attachments/assets/06a5414e-c9b1-4252-833f-a96ad2693d43)
![image](https://github.com/user-attachments/assets/28bec53b-ee31-4e6f-9382-a2f5efbf7995)

6. The `eo-tides` code and examples live on Github here (https://github.com/GeoscienceAustralia/eo-tides). Our first step is to get a copy of `eo-tides` inside the DEA Sandbox so we can run it interactively.
The commands below will create a "clone" of the `eo-tides` repository, and then install `eo-tides` as a Python package so we can use it. First, run this command in the terminal to create a new folder:
```
mkdir dev
```
Then navigate inside it:
```
cd dev
```
Then clone `eo-tides`:
```
git clone https://github.com/GeoscienceAustralia/eo-tides.git
```
And finally, install `eo-tides`:
```
pip install eo-tides
```
We are now ready to get started!

7. Using the file browser menu on the left, navigate to "dev/eo-tides/docs/notebooks/". You will see a list of "Jupyter Notebook" files:

![image](https://github.com/user-attachments/assets/0a616fbf-00e5-46e0-aa5e-a5d825c18571)

