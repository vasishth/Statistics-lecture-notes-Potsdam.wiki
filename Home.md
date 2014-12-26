Welcome to the Statistics-lecture-notes-Potsdam wiki! These are notes I keep for obscure things that I have to do periodically, but forget how to do. This page may be useful to students in my courses.

# R maintenance

-Always reinstall X11, R, RStudio after upgrading Mac OS X. 

# Obscure R commands 

- You want to search a column of a data frame using regular expression search, and recode that column.

Example: 

    ## binarize status:
    status2<-ifelse(grepl("^dead",AHprostate$status) & 
             apply(AHprostate,1,
                   function(x) 
                     grepl("^dead",x[4])),1,0)

Note to self: see MAS6012Ex3 for context.