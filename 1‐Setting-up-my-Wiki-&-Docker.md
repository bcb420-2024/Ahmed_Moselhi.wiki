# Goal
Set up my github Wiki and Docker on my device.

# Time Estimate
**Estimated:** 60 minutes  
**Actual:** 30 minutes 

# Workflow

Installed Docker and pulled [latest image](https://hub.docker.com/r/risserlin/bcb420-base-image):

```
docker pull risserlin/bcb420-base-image
```
Run Docker container:
```
docker run -e PASSWORD=<my_password> -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024
```
Logged onto ```http://localhost:8787``` and created a test Rstudio file.

Shut down my container and verified the file was saved locally.  
<img width="222" alt="Screenshot 2024-01-12 at 10 25 17 AM" src="https://github.com/bcb420-2024/Ahmed_Moselhi/assets/47895966/b9704afa-61d3-46b3-9d21-ea597bc5ac39">


# Tasks Completed
1. Submitted an issue and received my github repo.
2. I made my Wiki in my repo and added some personal information.
3. Started my course journal for the wiki and docker set up.
4. Added my links to the main student wiki page.
5. Installed docker and created a new winter2024 docker image for my intel mac.
6. Tested docker and verified my ability to save files locally.

# Conclusion
Setup was straightforward and I didn't run into any significant issues.

# Next Steps
* Go through the R basics course 

# License
This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

