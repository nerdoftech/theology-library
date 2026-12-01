# Theology Library

Public-domain classics of Protestant theology and history, as searchable plain text. PDFs are included only where the text is rough OCR or missing, so the page scans are needed to check wording.

Most texts come from the [Christian Classics Ethereal Library](https://ccel.org) (CCEL), the [Internet Archive](https://archive.org) and the [Spurgeon Archive](https://archive.spurgeon.org). CCEL's files are free to copy for non-commercial use as long as they are not modified.

## Contents

| Author | Work | Folder | Notes |
|---|---|---|---|
| John Chrysostom (c.347–407) | Homilies on 1 & 2 Corinthians (NPNF1-12) | `church-fathers/` | CCEL |
| Augustine (354–430) | Homilies on John and 1 John (NPNF1-07) | `church-fathers/` | CCEL |
| Martin Luther (1483–1546) | Epistle sermon for the 10th Sunday after Trinity, 1 Cor 12:1–11 (Lenker tr.) | `martin-luther/` | |
| John Calvin (1509–1564) | *Institutes of the Christian Religion* (Beveridge tr., 1845) | `calvin-institutes/` | One file per Book; cite Book.Chapter.Section |
| John Calvin | Commentaries on Romans, 1 Corinthians (vol. 1), Galatians & Ephesians, Acts (vol. 1) | `calvin-commentaries/` | Calvin Translation Society, CCEL |
| John Knox (c.1514–1572) | *History of the Reformation in Scotland* (Lennox ed., 1905), with the Scots Confession and First Book of Discipline; *Works* vol. 1 (Laing, 1846); *First Blast of the Trumpet* (Arber reprint, 1878) | `john-knox/` | CCEL |
| "Junius Brutus" (Mornay and/or Languet) | *Vindiciae contra tyrannos*: English tr. (London, 1689); Latin eds. of 1589 (Library of Congress, Jefferson copy, bound with Beza's *De iure magistratuum*) and 1610 | `vindiciae-contra-tyrannos/` | PDFs + OCR text; 1589 scan has no text |
| Thomas Brooks (1608–1680) | *Works* vol. 3 (Grosart ed., 1866), incl. *The Unsearchable Riches of Christ* | `thomas-brooks/` | Raw OCR |
| Thomas Watson (c.1620–1686) | *A Body of Divinity*; *The Art of Divine Contentment* | `thomas-watson/` | CCEL |
| John Owen (1616–1683) | *Works* vol. 4 (Goold ed., 1852), incl. *A Discourse of Spiritual Gifts* | `john-owen/` | Raw OCR |
| John Bunyan (1628–1688) | *Grace Abounding to the Chief of Sinners* | `john-bunyan/` | CCEL |
| Benjamin Keach (1640–1704) | Keach's Catechism (The Baptist Catechism), 118 questions with proofs | `keach-catechism/` | Markdown + JSON |
| Matthew Henry (1662–1714) | *Commentary on the Whole Bible*, 6 vols. | `matthew-henry-commentary/` | Text of the CCEL edition |
| John Gill (1697–1771) | *Exposition*, 1 Corinthians 12 | `john-gill/` | |
| Jonathan Edwards (1703–1758) | *Charity and Its Fruits* | `jonathan-edwards/` | |
| Sir Lancelot Brenton (1807–1862) | The Septuagint in English (1851), with the Apocrypha; plus the modernized LXX2012 edition | `brenton-septuagint/` | eBible.org, public domain |
| Philip Schaff, ed. (1819–1893) | *Creeds of Christendom* vol. 3 (Westminster Confession, Heidelberg, Savoy, etc.); Westminster Form of Church Government | `historic-creeds/` | |
| C. H. Spurgeon (1834–1892) | *The Treasury of David*, all 150 Psalms | `spurgeon/treasury-of-david/` | One file per psalm in `text/psalms/`; Psalm 119 is raw OCR, with the scan in `archive-org-1882-edition/` |
| C. H. Spurgeon | Sermons: New Park Street & Metropolitan Tabernacle Pulpit, 63 vols. (1855–1917) | `spurgeon/sermons/` | `sermon-index.md` lists about 3,500 sermons by number, title and Scripture text |
| C. H. Spurgeon | *All of Grace*, *Morning and Evening*, *Faith's Checkbook*, *A Puritan Catechism*, *Commenting and Commentaries*, *Sermons on Proverbs*, *Till He Come* | `spurgeon/other-works/` | CCEL |
| Abraham Kuyper (1837–1920) | *The Work of the Holy Spirit* (1900); *Calvinism: Six Stone-Lectures* (1899); *To Be Near Unto God* (1918) | `abraham-kuyper/` | Stone Lectures: scan PDF + uncorrected OCR |

## Using the text

- Files marked "raw OCR" contain scanning errors. Check the PDF or another edition before quoting exact words.
- Search across everything with e.g. `grep -ril "lesser magistrate" .`, or search Spurgeon's sermons by passage in `spurgeon/sermons/sermon-index.md`.
- Older works keep their original spelling and use the KJV or their own translations of Scripture.

Only works in the public domain are included. Modern translations and editions still under copyright are left out.
