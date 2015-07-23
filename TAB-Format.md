# MIABIS SAMPLE TAB Format #

## Introduction ##

The MIABIS SAMPLE TAB format describes samples, one sample per row. Columns are separated by tabulations.

## Column definitions ##

The column contents should be as follows:

  1. **Sample ID**, Unique ID of the sample within a sample collection, often represented by the sample barcode; text identifier, recommendation maximum 30 characters. It corresponds to the field [MIABIS-39] (https://github.com/MIABIS/miabis/wiki/Data-describing-Sample).
  1. **Parent sample ID**, Unique ID within a sample collection of a parent sample. Only if the sample has a parent sample i.e. if the sample itself is an aliquot or a derivative from another sample.  It corresponds to the field [MIABIS-40] (https://github.com/MIABIS/miabis/wiki/Data-describing-Sample).
  1. **Material type**, The biospecimen type saved from a biological entity for testing, diagnostic, propagation, treatment or research purposes. It corresponds to the field [MIABIS-41] (https://github.com/MIABIS/miabis/wiki/Data-describing-Sample) and can only take one of the values defined [here](https://github.com/MIABIS/miabis/wiki/Structured-data-and-lists#material-type).
  1. **Storage Temperature**, The long term storage temperature at which the samples are stored after preparation. It corresponds to the field [MIABIS-42] (https://github.com/MIABIS/miabis/wiki/Data-describing-Sample) and can only take one of the values defined [here](https://github.com/MIABIS/miabis/wiki/Structured-data-and-lists#storage-temperature).
  1. **Sampled Time**, The time when the sample is taken according to ISO 8601 _i.e._ YYYYMMDDThhmm. It corresponds to the field [MIABIS-43] (https://github.com/MIABIS/miabis/wiki/Data-describing-Sample).
  1. **Anatomical site**, The anatomical position of the body where the solid sample was taken from. [MIABIS-44] (https://github.com/MIABIS/miabis/wiki/Data-describing-Sample). It is composed by several fields separated by "," in the following way: `id,ontology_name,version,code,description`. _e.g._ `EFO:0000815,Experimental Factor Ontology (EFO),2.62,EFO,A myogenic muscular organ found in the cardiovascular system`.
  1. **Biobank ID**, Textual string of letters starting with the country code (according to standard ISO1366 alpha2) followed by the underscore “_” and post-fixed by a biobank ID or name specified by its juristic person (nationally specific). It corresponds to the field [MIABIS-01] (https://github.com/MIABIS/miabis/wiki/Data-describing-Biobank).
  1. **Biobank Acronym**, Textual string of short name in use for the biobank. If applicable. It corresponds to the field [MIABIS-02] (https://github.com/MIABIS/miabis/wiki/Data-describing-Biobank).
  1. **Biobank Name**, Textual string of letters denoting the name of the biobank in English. It corresponds to the field [MIABIS-03] (https://github.com/MIABIS/miabis/wiki/Data-describing-Biobank).
  1. **Biobank URL**, It corresponds to the field [MIABIS-04] (https://github.com/MIABIS/miabis/wiki/Data-describing-Biobank).
  1. **Biobank Contact Information**, Textual string of letters denoting the juristic person e.g. a university, concern, county council etc. for the biobank. It corresponds to the field [MIABIS-06] (https://github.com/MIABIS/miabis/wiki/Data-describing-Biobank). It is composed by several fields separated by "," in the following way: `id,first_name,last_name,phone,email,address,zip_code,city,country`. _e.g._ `1,Sherlock,Holmes,,sherlock@london.com,221B Baker Street,82152,London,UK`.
  1. **Biobank Description**, Textual string of letters with a description about the biobank in English. It corresponds to the field [MIABIS-06] (https://github.com/MIABIS/miabis/wiki/Data-describing-Biobank).
  1. **Biobank Country**, ISO-standard (3166 alpha2), two letter code for the country of the biobank. It corresponds to the field [MIABIS-08] (https://github.com/MIABIS/miabis/wiki/Data-describing-Biobank).