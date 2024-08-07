# Data uploads and processing
The data upload and processing functionality is contained in the 'src\sgr_data' directory/package. The head function in this package s the 'processRawData' function that:
1. Checks for new data added to the 'src\sgr_data\data\raw_data' directory (these are currently .csv files)
2. Loads new data via the 'uploadData' function and adds those to memory as pandas dataframes
3. Sequentially validates new data using the respective pydantic schemas held in 'src\sgr_data\validate\schemas' directory (these are called from 'src\sgr_data\validate\modules\...')
4. Undertakes further validation as needed (for example plot 'state' is checked for sowing/termination activities to ensure logical progression of the state of the plot over time
5. Processed data is saved in 'sgr\data\validated_data\...'
6. Additional updates are made (e.g. the plotStateData.csv file is updated to reflect relevant state changes)

## Key elements of this process detailed in this wiki include:
1. The schema definition approach and current schemas in the toolset
2. Entering new data in provided input templates OR using the input data template mapping function
3. Validation - error/exception messages
4. Checking success of the data upload/validation process
5. What next? 

