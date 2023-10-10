# About this project
The goal of Sub-Project 2 is to generate synthetic clinical data in a geographic perspective. The aim of this project is to simulate clinical data to gain insight into the impact of socio-economic factors on clinical health in different geographic contexts. The results of the project will support geographic health research and policy development, providing a basis for innovation in healthcare. Additionally, this would enable in building a foundation to generate synthetic patient data for a variety of countries.

# Planning this project
In planning this project, we began by reviewing previous teamwork and the Synthea wiki for relevant information and resources on generating synthetic clinical data. To ensure the smooth running of the project, we established effective communication channels, including regular meetings with our mentor, daily communication between team members, and group meetings on campus. These communication channels helped coordinate efforts and solve problems. Next, we set out to collect and prepare data. As synthea is programmed to generate data for United States of America, we strategised and developed innovative methods to generate synthetic clinical data which could be extended to any country or region. These synthetic data will be used in future studies, providing a valuable resource for the field of geographic health.


# MATLAB
We ended up choosing R and Python over MATLAB because of its relatively low usage and applicability in the field of data science and analytics.
For example, MATLAB has a relatively small ecosystem in the field of data science and geographic data visualization, which is not as rich as compared to R and Python. This results in a relative lack of resources and support for data processing, visualization and problem-solving.
While MATLAB has some visualization tools, they are relatively basic and difficult to implement for advanced geographic data visualization such as generating geographic charts and regional maps (choropleth maps). In our project, our goal is to create geographic charts to show the impact of socio-economic and geographic factors on mental health issues in Victoria, Australia, where R and Python are strong in geographic data visualization. Finally, MATLAB can experience limitations when working with large data files, resulting in an inability to efficiently process the data generated. In our project, we need to deal with a large amount of data and therefore need a more flexible tool to manage and visualize this data.
In summary, due to the limitations of MATLAB in terms of data science, geographic data visualisation, and community support, we chose R and Python as the project tools to successfully achieve the goals of Sub-Projects 1 & 2, specifically creating geographic charts and visualising geographic data.


# Project Process

The guidelines mentioned on the GitHub repository for Synthea and Synthea-international suggest replacing the demographics.csv and zip codes.csv files for generating data for other regions.
Apart from these basic files, several other files from Synthea's geography folder can be modified to cater to an in-depth research goal.


## Project milestone 1

An important aspect of data generation is to feed accurate primary data. This typically meant finding different data resources on the ABS website (government data website for respective countries) to get an idea about the population distribution. In the pursuit of our goal, we identified a series of hurdles with the dataset and consistency.

The format for demographics file as mentioned on the synthea repository https://github.com/synthetichealth/synthea/wiki/Demographics-for-Other-Areas suggests recording proportion of population within a series of income brackets. However, inconsistencies in the currency format and lack of accessible data resulted in modifying the format of the said columns. We applied transformations on the income quartiles instead of actual income values to get an idea of income distribution amongst the population.

Additionally, the demographics file required having a county number and county name. Depending on the country of target, the naming convention changes for localities and potentially, countries may not have sufficient information in this regard. To counter this problem, for Australia, we applies Local Government Area number and names instead of county. 

After making modifications in the dataset structures and information convention, we were able to produce the demographics file for Australia (Victoria). Using similar principles demographics files can be generate and updated as required for each country.


## Project milestone 2

In the second milestone of the project, we will further deepen our research and improve the project. Key work in this phase includes:
Cloud database: we explored plans to put datasets into the cloud to better manage and share data.
Geographic data visualization: we continued to work on data visualization tools to enable more interactive geographic charts.
Project documentation: we refined the technical documentation for the project and created a team Wiki page so that team members and future students can easily find information and resources.

# Conclusion and Recommendations

Recommendations:
Based on our experience with the project, we offer the following specific recommendations to further improve the project and ensure its sustainability:
Ongoing Documentation of Data Generation and Cleaning: we recommend continuing to document the steps of data generation and cleaning in detail and documenting this information. This will help future team members to be able to easily reproduce the work and ensure data consistency and quality.
Ongoing Team Collaboration: We recommend continued team collaboration, including regular meetings and information sharing. This helps the project run smoothly and issues are resolved in a timely manner.

