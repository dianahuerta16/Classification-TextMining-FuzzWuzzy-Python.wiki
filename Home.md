Welcome to the Classification-TextMining-FuzzWuzzy-Python wiki!

#if libraries are not installed....
pip install fuzzywuzzy 
pip install pandas
pip install numpy
pip install python-Levenshtein

python 

#import libraries
import pandas as pd
import numpy as np
from difflib import SequenceMatcher
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
import python-Levenshtein

#check working directory 
import os
os.getcwd()

#set file path if needed to read excel or csv file 

#import excel table and specify column (data) type
data = pd.read_excel('filename.xlsx', dtype = {'col1': str, 'col2': str})
data

# change NaN as blank strings 
#note: NaN is treated as a float in python
data.replace(np.nan, "", inplace=True)

#add column with partial ratio
data['partial_ratio'] = data.apply(lambda x: fuzz.partial_ratio(x['col1'], x['col2']), axis=1)
data

#add column with ratio
data['ratio'] = data.apply(lambda x: fuzz.ratio(x['col1'], x['col2']), axis=1)
data

#print col1 and col2 values when simple ratio is >= 80 i.e. strings match 80% or more
#note that the threshold can be changed to be more restrictive or more less strict

data2 = data.loc[data['ratio'] > 79]

#write and save to a workbook
data.to_excel("filename.xlsx) #full dataframe 
data2.to_excel("filename.xlsx")  #subsetted data frame