# A lifetime of acquaintances

Interactive companion to *When the Dead Outnumber the Living: Mortality and New Acquaintances over the Life Course*, by Naif A. Alsharabi, Rahma Zayoud, Sghaier Guizani and Habib Hamam.

Open index.html in a modern browser. No installation, login or internet connection is needed. Select female or male and an integer age from 1 through 105. The two charts show complementary modeled shares among all people ever known by that age. The timeline shows how those shares change. No personal data are stored or submitted by the application.

## Interpretation

These estimates describe a model population, not the actual people in a reader's life. First encounters are approximated by first-time contacts in eight European countries. Each contact is assumed equally likely to become an acquaintance. The 2006 period mortality schedule is held fixed. Observers' recorded sex selects the survey encounter curve. The ages and recorded sexes of contacts determine their modeled survival. Contacts without recorded sex use the joint schedule. Each year is read from a quarterly model. Intervals are pointwise percentiles of 1,000 within-group participant resamples, holding mortality fixed. Counts are normalized per 1,000, not estimates of network size.

The embedded values for each sex are triples of deceased fraction, lower percentile and upper percentile, ordered from age 1. The crossing is interpolated on the quarterly grid. The study notebook exports reader.json and the standalone application from those calculations. Version 1.1 contains only aggregate output.

## Sources

- [POLYMOD study](https://doi.org/10.1371/journal.pmed.0050074), Mossong et al. (2008)
- [United Nations World Population Prospects 2022](https://population.un.org/wpp/), single-year mortality rates
- [Source repository](https://github.com/hamamh66/lifetime-acquaintances)

[Open the live explorer](https://hamamh66.github.io/lifetime-acquaintances/index.html)

## Feedback

Choose a topic, write a message and select **Open email draft**. Check the draft and send it to Prof. Habib Hamam at Habib.Hamam@umoncton.ca from your own email account. Use **Copy message** if no email client is configured. The app does not transmit feedback automatically and never attaches the age or sex selections.
