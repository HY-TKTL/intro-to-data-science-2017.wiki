# Exercise 1 - MapReduce

See [last week's exercise 1](https://github.com/HY-TKTL/intro-to-data-science-2017/wiki/Week-3) (which was left for this week because of problems with the cluster.)

# Exercise 2 - Deep learning

This week we'll be looking at a bit of deep learning. To get you started off nicely, this exercise is given as a Jupyter Notebook, along with a `requirements.txt` file which you can download [here](https://github.com/HY-TKTL/intro-to-data-science-2017/blob/master/week4.zip). 

Here's some instructions on how to get the notebook running, but if you're confident in your skills you can skip these and install any missing packages yourself. You'll just have to go through the packages imported in the notebook and install them manually with `pip3 install <package>`. The notebook should work with Python2 as well, but it's recommended to use Python 3. 

If you have issues, please complain in Piazza.


### Setup

Unzip the `.zip` file you downloaded, and open a terminal in that directory. 

1. Run 
    ```
    virtualenv -p python3 venv
    ```
    to create a clean Python3 virtual environment for our new packages. If you don't have virtualenv installed, you might have to run `sudo pip3 install virtualenv` or `conda install virtualenv` if you are using Anaconda.

2. Activate the virtual envirnment by running 
    ```
    source venv/bin/activate
    ```
    in the same folder. Your command line should display that the virtual env is active by changing into something like `(venv) user@pc:~/intro-to-ds/`

3. Next, install the dependencies provided in the zip file by running 
    ``` 
    pip3 install -r requirements.txt
    ```

4. Next we'll install the virtualenv we created as a kernel into Jupyter, so that we can run our notebooks from it. Simply run

    ```
    python -m ipykernel install --user --name venv
    ```

5. Now run `jupyter notebook` and a website in your browser should pop up. If it doesn't, check the link in the terminal output and open that in your browser.

6. You should see `Exercise 1.ipynb` in the file selection. Click on it, and make sure that your kernel is set as `venv` by selecting "Kernel" -> "Change kernel" -> "venv" from the top navigation bar.

7. Next, just follow the instructions in the notebook. Whenever you want to return to the exercise, you need to activate the virtual env by running `source venv/bin/activate`.

# Exercise 3 - Privacy and Data Protection

> NOTE: THIS EXERCISE WILL POSSIBLY BE POSTPONED UNTIL NEXT WEEK. WE'LL INFORM YOU ABOUT THIS ON PIAZZA SOON.


First, look up the ([European Data Protection Regulation](http://eur-lex.europa.eu/legal-content/EN/TXT/PDF/?uri=CELEX:32016R0679&from=en) ("GDPR"). Note that Articles 1-99 start on p. 32 of the document. We will refer to the articles and their parts by, e.g., "Art 6 (1) a) GDPR" which means Article 6 ("Lawfulness of processing"), first paragraph, item a in the GDPR.

1. Valid Consent? 

   Find a service you use to which you have given *consent* for the processing of your personal data (Art 6 (1) a) GDPR).
   Have a look at the privacy notices, policies, or settings of this service. 

   - Are the basic legal conditions for this consent in your opinion in line with the new requirements and conditions set by the GDPR?

   - You should provide an answer with justification based on the GDPR, where you refer to specific articles and paragraphs. 

2. Your Right to Access your Personal Data 

    You have the right to know if personal data about you is processed by a controller. You also have the right to get access to, for example, the processing purposes, the data categories, data transfers, and duration of storage. 

    - Find the relevant parts in GDPR and study your rights as a "data subject".

    - File a right to access -request with a data processing service of your choosing. Describe the mechanism that is put in place by the service to enable you to exercise this right (if any).

    - Whether you get a response or not, think about how well your rights as a data subject are respected in practice. Your answer should again refer to specific articles and paragraphs of the GDPR.

3. Anonymisation & Pseudonymisation 

    - What is the difference between anonymisation and pseudonymisation of personal data?

    - Take a look at the article [Robust De-anonymization of Large Datasets
(How to Break Anonymity of the Netflix Prize Dataset)](https://arxiv.org/pdf/cs/0610105.pdf). You are not expected to go deep into the technical detail. The main point here is the possibility to break anonymity using machine learning techniques.

    - Having read the above article, considering data processing technologies and machine learning: can personal data ever be really anonymised? Try to invent good ways to anonymise data with minimal loss of information in some example data science application where personal data needs to be shared.
