# Purpose
This was created as a research project by Dr. Mathieu Blanchette for my independent research course (COMP396). The goal of this project is to take methylated data and orthogonalize it. What does that mean in layman's terms and why?

The problem with medical data is that sometimes we lose or do not have access to patient data, but only their methylation profiles at certain probe sites. A recent appraoch by Dr. James Wagner uses linear algebra to break down methylation data into 2 matrices, the cell component composition of the patient and the methylation of a probe site if that cell was 100% of that cell component. However the problem with linear algebra is that there are many matrices solutions. Orthogonalization tries to calculate as many solutions as possible. For more information please see the paper attached

# Description
This is a simple optimization problem in the context of biology. Using a dynamic programming solution of limiting the values in my matrices to allowable values (e.g.  methylation percentage between 0-100) and pushing them to perceived estimated values (methylated values should be <10% or >90% as a site can either be fully or not at all methylated), we come to apprx correct matrices.

# Files Included
*1) The actual program written in C++
*2) Simulated data to test the code on
*3) Figures proving that it works and supplemental data
*4) The paper I wrote regarding the project