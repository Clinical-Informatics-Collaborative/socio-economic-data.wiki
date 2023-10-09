# About this project

This subproject aimed to find a way to seamlessly link socio-economic data to clinical data and visualize it. By utilizing languages and software commonly seen in the clinical research industry, we aimed to empower researchers, clinicians, and new student interns with a clean and user-friendly dashboard to gain insights into the relationship between socio-economic conditions and health outcomes. Our project focuses only on data in Australia; however, we hope that one day our project can be expanded to include other regions as well. 

# Planning this Project

## Project-related resources
We've compiled some useful resources to read through that helps you get an idea of this sub-project.

- [Synthea Github repo and wiki](https://github.com/synthetichealth/synthea)
- [Synthea data and Australian demographic data we generated - synthea 2023 folder](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/Shared%20Documents/Forms/AllItems.aspx?csf=1&web=1&e=nuYayz&cid=19b1b5ac%2D0223%2D4203%2Da521%2D4f50200c0188&FolderCTID=0x0120008FF8F20683AC284798EA496C639CC069&id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FClinical%20Dashboards%2Fsynthea%202023&viewid=afd55542%2D8e3a%2D4327%2D95f9%2D63450ae10d2a)
- [Technical notes](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/Shared%20Documents/Forms/AllItems.aspx?csf=1&web=1&e=nuYayz&cid=19b1b5ac%2D0223%2D4203%2Da521%2D4f50200c0188&FolderCTID=0x0120008FF8F20683AC284798EA496C639CC069&id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FClinical%20Dashboards%2F2023%20Semester%202%20Technical%20notes&viewid=afd55542%2D8e3a%2D4327%2D95f9%2D63450ae10d2a)
- [Previous team's Git repo on clinical dashboard](https://github.com/Clinical-Informatics-Collaborative/clinical_dashboards/tree/07b1296351f4b2208a85569bd94f792a3216198f)


# Project Process
## Communication channel
To get help

Weekly Technical and non-technical meetings with Supervisors.

Daily communications on Teams via Chat.

Small group in-person meetings on campus. 

## Collecting Data

## Socio-economic Data

Socio-economic data is collected from socio-economic indexes of areas (SEIFA) on the Australian Bureau of Statistics (ABS) website. 
Link: https://www.abs.gov.au/websitedbs/censushome.nsf/home/seifa 

To prepare the data set and ensure its relevance to our project, it is essential to understand the concepts and explanatory contents of SEIFA data. First, we chose and combined the columns with the useful information for our analysis from different sheets into one table. Second, considering multiple socio-economic factors in the file, we decided to include relative socio-economic disadvantage, relative advantage and disadvantage, and economic resources for later analysis. More, we chose to keep scores and deciles for measurements and plotting purposes. 

### Synthetic Clinical Data

Since patient data is highly sensitive and confidential, we utilized a tool called SYNTHEA to generate synthetic patient data. SYNTHEA is an open-source synthetic patient report generator designed to create realistic but also diverse healthcare data to be used for analysis. This tool requires the user to change parameters relating to demographics and medical conditions to generate different patient reports. By using SYNTHEA to generate our dataset, we can avoid concerns surrounding real patient privacy and create a useful dataset that will bring insight to the project.

## Preprocessing and Analysis of Data

To prepare the data for modeling and visualization, it is important to access and preprocess geographical boundaries. There are ASB structure geographic units, including SA1, SA2, SA3, and SA4, as well as non-ABS structure units, such as postal areas, local government areas, suburbs and localities, etc. As for our project, we aim to produce final maps of Australia as well as other countries. We thus chose postcodes for geometry analysis. 

For converting SA2 statistics into postcodes, this file would be helpful to do so. 

https://wehieduau.sharepoint.com/:x:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Clinical%20Dashboards/2023%20Semester%202%20Technical%20notes/SEIFA%20dataset/2022%20Locality%20to%202021%20SA2%20Coding%20Index.csv?d=wb7487dfe85484c46aded9f07def7a07a&csf=1&web=1&e=EVLi3u

# Conclusion and Recommendations

In Sub-Project 1, we successfully achieved our goal of seamlessly linking and visualizing socioeconomic data with clinical data.
Our goal was to provide researchers, clinicians and new student interns with a clean and user-friendly dashboard for delving into the relationship between socioeconomic status and health outcomes. We focus on Australian data, but we hope to expand to other regions in the future. We were successful in obtaining Socio-Economic Index data (SEIFA data) from the Australian Bureau of Statistics (ABS) website. To suit our project needs, we processed and transformed the data as necessary to ensure its readability. We selected specific socio-economic factors for use in subsequent analysis and visualization. We plan to create choropleth maps using anxiety score and quartiles to visualize socioeconomic data. 

While Sub-Project 1 has made good progress, we can further improve and expand the project. The first is to consider data diversity and consider including more socio-economic factors in the data analysis to gain more comprehensive insights. The second is that geographic scalability can be considered and consider how the project can be extended to other geographic areas to allow for cross-regional comparisons. The user feedback aspect could also be improved by collecting feedback from users to ensure that the dashboard meets their needs and that improvements are made in future projects. Overall, we look forward to expanding this project in the future to provide valuable insights to a wider range of researchers and decision-makers.


Maybe not involve technical part:
(how we decide to choose these platforms)
Programming language: r, python
The IDE: R studio, Jupyter notebook