## Onbroading

**General/random onboarding page**: 
- https://broadinstitute.atlassian.net/wiki/spaces/IP/pages/21726373/Orientation+for+Profiling+Imaging+Platform
- Example GitHub page: https://github.com/broadinstitute/cell-health
- Image Profiling group wiki: http://ipwiki.bitnamiapp.com/AWS_(Amazon_Web_Services)
-Printing https://intranet.broadinstitute.org/bits/service-catalog/equipment-support/printing-scanning

## Michaels Resources
Drive folder: https://drive.google.com/drive/u/0/folders/1MJMd0L-wf7P1BcjxiX1gutxlPveFKAkT
Gotchas List: https://docs.google.com/document/d/1iXz2HzdNHosqp8mImZgWepFh6IFceh49p5HP73xRrAc/edit
Long Questions List: https://docs.google.com/document/d/10hQ9T3NxxRvPAk3P1OTPpyvOMeE9y9wrEongQeays7w/edit?usp=sharing



# Profiling

**Allpowerfull image explaining the process**
https://github.com/broadinstitute/lincs-cell-painting/blob/master/profiles/media/cytominer_workflow.png
<img width="1235" alt="Screen Shot 2021-04-13 at 11 20 42 AM" src="https://user-images.githubusercontent.com/56402523/114577979-7e92e080-9c4a-11eb-824a-3f5bd603825c.png">
Image taken from https://paperpile.com/app/p/6b07ac0c-363f-0820-96e0-16b37b9dcfb0

## Cytominer
https://github.com/cytomining/pycytominer/tree/master/pycytominer
Pycytominer is a pipeline API from Greg which deals with all things processing from Level 1 to post-processing. 

### Cytominer-eval 
https://github.com/cytomining/cytominer-eval/tree/master/cytominer_eval
Docs: https://cytominer-eval.readthedocs.io/en/latest/
Cytominer-eval includes many evaluation methods including
- Precision @k 
- average Precision 
(we could add more here)



# Other Stuff
General Cell Painting page: https://github.com/broadinstitute/lincs-cell-painting/tree/d471bbd38d9a13aa3ea1681337718bcba552fa16

## Niranj work
https://github.com/jump-cellpainting/jump-cellpainting
Niranj has been working on the JUMP project for 18 months. 

## Adeniyi work
https://github.com/broadinstitute/lincs-profiling-comparison/tree/master/1.Data-exploration/Profiles_level4/cell_painting
Link goes to a analysis page with some helpful processing steps

Example of a paper outline: 
https://docs.google.com/document/d/1AK2SaqG_Pd9h3erFcufzQSzInLrWeGx6aS20RFDL3AA/edit

```
python3 deepprofiler --root=/home/ubuntu/dp/features1/ --config=config.json --metadata=sub_index.csv --logging=log.key --exp efficientnetB0 profile 

```
`command &> file`


## Dealing with a large number of files
mv will be very slow and give `too many arguments` errors. 
Workaround: 
* tar.gz 
* find . -name "*png" -print > list.txt

Work with tar: 
```
tar cvfz FILENAME.tar.gz DIRECTORY/
tar -zvxf ../test/test.tar.gz
tar cvfz ../move1.tar.gz --exclude=sc-metadata.csv *
```
`
find . -name “*.png” -print > list.txt 
tar cvfz ../sample5.tar.gz --files-from list.txt
`

`
find /home -iname '*.zip' -exec mv '{}' /backup/ \;
`

`du -a | cut -d/ -f2 | sort | uniq -c | sort -nr 
`

`echo "$(tail -n +2 file.txt)" > file.txt
`

`2>&1 | tee SomeFile.txt
`
