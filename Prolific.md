[Prolific](https://www.prolific.com/) is a platform for hiring and managing raters that is widely used by researchers.
Raters can be hired from Prolific and redirected to our application for the actual ratings.
In order to do that, administrators first need to create a study in [Prolific's app](https://app.prolific.com/researcher/get-started), modify the link to the dataset, and get the complete code of that study.

![image](https://github.com/user-attachments/assets/2d8d0272-00f2-4cac-926a-64f4af5eee83)

![image](https://github.com/user-attachments/assets/b7cbcc4e-245e-4820-a6be-7de2e3476aae)

![image](https://github.com/user-attachments/assets/c3f975dd-8dfe-4780-997b-36e151650499)

The second step is linking our dataset to that study by modifying 3 fields in the dataset configuration:

* **Rater management**: change to PROLIFIC.
* **Complete code**: change to the one that is from the Prolific's study. This one is for redirecting raters back to Prolific after they finish the survey on our application.
* **API token**: change to the Prolific's API token of the user who created that study in Prolific app. 
This information is required for monitoring submission status in the dataset overview page.

![image](https://github.com/user-attachments/assets/024998b9-a24f-4023-b2ff-0810796d2c50)

The Prolific's API token can be got from the Prolific's app.

![image](https://github.com/user-attachments/assets/ae71ff37-732d-49ef-9fb4-b131e4e7e118)

