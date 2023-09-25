# About this project

This subproject aimed to find a way to seamlessly link socio-economic data to clinical data and visualize it. By utilizing languages and software commonly seen in the clinical research industry, we aimed to empower researchers, clinicians, and new student interns with a clean and user-friendly dashboard to gain insights into the relationship between socio-economic conditions and health outcomes. Our project focuses only on data in Australia; however, we hope that one day our project can be expanded to include other regions as well. 

# Planning this Project

### Previous Works

Synthea wiki: url

# Project Process
## Communication channel
To get help

Weekly Technical and non-technical meetings with Supervisors.

Daily communications on Teams via Chat.

Small group in-person meetings on campus. 

## Collecting Data

### Socio-economic Data

Socio-economic data is collected from socio-economic indexes of areas (SEIFA) on the Australian Bureau of Statistics (ABS) website. 
Link: https://www.abs.gov.au/websitedbs/censushome.nsf/home/seifa

We aim to merge socioeconomic data with generated clinical data, and further apply this technique to other countries. Thus, while searching for SEIFA data, we need to find the data set based on postal areas, instead of SA2 which is commonly used on ABS and not applied in other countries. 

To prepare the data set and ensure its relevance to our project, it is essential to understand the concepts and explanatory contents of SEIFA data. Since we mainly use Python and R for programming, we need to convert the data set into the required form to ensure its readability. 

First, there are several sheets in the SEIFA data file, we need to choose and combine the columns with the useful information for our analysis from different sheets into one table. It can be done by splitting different sheets and then reading each sheet as a table in Python, or manually modifying inside the CSV file. 

Second, considering multiple socio-economic factors in the file, we decided to include relative socio-economic disadvantage, relative advantage and disadvantage, and economic resources for later analysis. We do not need all these factors for data visualization, and it is up to later analysis and selection, so for now we can include as many as we want. Additionally, SEIFA data use a variety of measurements, such as scores, ranks, percentiles, and deciles. Since we aim to create a choropleth map that uses color variation for visualizing, I chose to keep scores and deciles for later analysis and visualization. In addition, since we mainly use Python and R as programming languages, CSV files would be a great choice to store the data. 



### Synthetic Clinical Data

## Preprocessing and Analysis of Data

# Conclusion and Recommendations

In Sub-Project 1, we successfully achieved our goal of seamlessly linking and visualizing socioeconomic data with clinical data.
Our goal was to provide researchers, clinicians and new student interns with a clean and user-friendly dashboard for delving into the relationship between socioeconomic status and health outcomes. We focus on Australian data, but we hope to expand to other regions in the future. We were successful in obtaining Socio-Economic Index data (SEIFA data) from the Australian Bureau of Statistics (ABS) website. To suit our project needs, we processed and transformed the data as necessary to ensure its readability. We selected specific socio- economic factors for use in subsequent analysis and visualization. We plan to create choropleth maps using anxiety score and quartiles to visualize socioeconomic data. 

While Sub-Project 1 has made good progress, we can further improve and expand the project. The first is to consider data diversity and consider including more socio-economic factors in the data analysis to gain more comprehensive insights. The second is that geographic scalability can be considered and consider how the project can be extended to other geographic areas to allow for cross-regional comparisons. The user feedback aspect could also be improved by collecting feedback from users to ensure that the dashboard meets their needs and that improvements are made in future projects. Overall, we look forward to expanding this project in the future to provide valuable insights to a wider range of researchers and decision-makers.


Maybe not involve technical part:
(how we decide to choose these platforms)
Programming language: r, python
The IDE: R studio, Jupyter notebook