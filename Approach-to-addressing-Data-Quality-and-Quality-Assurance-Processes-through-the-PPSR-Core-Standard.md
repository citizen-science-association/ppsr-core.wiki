The citizen science domain is often criticized for generating data which has limited scientific value. In some cases such criticism may be fair, but in many cases the citizen science domain is unfairly attributed with producing "poor quality" data without considering factors such as "<strong>fitness for use</strong>".

In general, data users are interested in the following questions when considering trust in data for fitness for use:
<ul>
    <li>Where has the data come from?</li>
    <li>Who collected it?</li>
    <li>Is the accuracy and precision of the data adequate for the intended use?</li>
    <li>Were the collection, treatment methods and equipment suitable for the intended use?
    <li>Were the collection and treatment methods applied consistency for the whole dataset?</li>
    <li>What quality assurance, curation, validation & management processes have been applied to the data?</li>
    <li>What are the known and implied biases in the data?</li>
    <li>What conditions apply to using the data?</li>
    <li>How should the dataset be cited or referenced?</li>
    <li>How can the data be accessed and in what format(s) is it available?</li>
    <li>Is the data comprehensive & complete?</li>
    <li>Is a data management plan available for the data?</li>
</ul>

The PPSR-Core project is attempting to address many of the causal factors and underlying issues in respect to data and metadata associated trust in citizen science data. Whilst many of these issues are not unique to citizen science, they are frequently referenced, usually under the more general descriptor "poor data quality".

## Data Quality and Fitness for Use - some general principles
<ul>
    <li>All datasets have limitations.</li>
    <li>Data quality is a relative concept that relates to “fitness for the intended purpose”.</li>
    <li>Fitness for use should be assessed from the integrity of the data rather than from personalities or reputations.</li>
    <li>Metadata is critical for assessing fitness for use.</li>
    <li>Accuracy & precision are important for data interpretation and analysis.</li>
    <li>The more accurate a record is, the higher it’s “quality” is, as it has more potential for re-use across a wider range of situations.</li>
    <li>Data precision can be reduced for a particular use, but it cannot be enhanced.</li>
    <li>Historically, metadata standards and good, consistent metadata documentation practices have been very poor in both professional and non-professional science circles.</li>
    <li>Lack of trust and provenance prejudice really lie at the heart of the criticisms being levelled at citizen science in respect to perceptions of poor quality data.</li>
    <li>Metadata that describes the processes and protocols by which the data was created and treated are critical pieces of information to assist data consumers in making informed choices about fitness for use.</li>
    <li>Standards to consistently describe the provenance, treatment, DQ & QA curation, as well as data management, access, use and constraints of datasets.</li>
    <li>Within the data itself, indications of accuracy and precision are important.</li>
</ul>

## Factors Affecting Trust in Citizen Science Data

<table>
    <tr>
        <td valign="top"><strong>Accuracy</strong></td>
        <td><strong>How closely a data value for a property represents the real/true value of the property being measured.</strong>
            <p></p>
            <p><u>Problem:</u> <i>Citizen science data may not contain any metadata at the dataset level or meta-attribute information at the record level to describe accuracy for spatial, temporal, taxonomic and/or other aspects of the data. This makes it difficult for data users to interpret whether the data has been collected consistently or is an accuruate representation of what it is purported to be.</i></p>
            <p><strong>Recommended Best Practices</strong></p>
            <p>
            <ul>
                <li>Application developers should incorporate as many measures as possible into the design of the their systems, in both the metadata and observational data, to minimise opportunities for users to enter inaccurate data. These include but are not limited to:</li>
                <ul>
                    <li>Pre-population of fields where possible and appropriate</li>
                    <li>Locking of pre-populated values where only one value is possible (eg. Single species surveys)</li>
                    <li>Pre-population of date, time and co-ordinate fields derived from image metadata</li>
                    <li>Data type controls for consistent field behaviour</li>
                    <li>Mandatory and optional field controls</li>
                    <li>Validation and value constraints on fields</li>
                    <li>Auto-population of calculated values with auto-calc algorithm support</li>
                    <li>Making fields that should not be edited, non-editable</li>
                    <li>Mapping behaviours to minimise spatial errors</li>
                    <li>Field level help/tool tips</li>
                    <li>Accuracy and precision tagging support on key attributes (eg. Species, spatial)</li>
                    <li>Attribute mapping to industry standards at the database level</li>
                    <li>Data visibility constraint configuration/management</li>
                    <li>Data verification/moderation/curation features</li>
                </ul>
                <li></li>
                <li></li>
            </ul>
            </p></td>
    </tr>
    <tr>
        <td valign="top"><strong>Precision</strong></td>
        <td><strong>The range of uncertainty in the measured resolution of a property value.</strong>
            <p>Measures of the degree of precision in respect to the attribute types: spatial, temporal, taxonomic and/or other aspects of the data can be important when analysing the .
            <p><u>Problem:</u> <i>Including precision measures in citizen science projects can seem like an unnecessary complication for public contributors and therefore they are often omitted.</i></p>
            <p><strong>Recommended Best Practices</strong></p>
            <p>
            <ul>
                <li>Precision measures should be included within the data for all key attributes within the observational data to indicate the range of uncertainty in each observational measurement</li>
                <li>Include the units of measure within the database name as well as in the field display label or suffix</li>
                <li>Dataset metadata should indicate the maximum and minimum range values for precision of each attribute type in the dataset. This should ideally be dynamically derived from the observational data itself and stored as metadata properties that can be conveyed to other data repositories.</li>
                <li></li>
            </ul>
            </p></td>
    </tr>
    <tr>
        <td valign="top"><strong>Completeness</strong></td>
        <td><strong>Whether all of the required data is provided for all records in the dataset.</strong>
            <p><u>Problem:</u> <i></i>
            <p></p>
            <p><strong>Recommended Best Practices</strong></p>
            <p>
            <ul>
                <li></li>
                <li></li>
                <li></li>
                <li></li>
            </ul>
            </p></td>
    </tr>
    <tr>
        <td valign="top"><strong>Consistency</strong></td>
        <td><strong>Whether methods have been applied in the same way for all records.</strong>
            <p><u>Problem:</u> <i></i>
            <p></p>
            <p><strong>Recommended Best Practices</strong></p>
            <p>
            <ul>
                <li></li>
                <li></li>
                <li></li>
                <li></li>
            </ul>
            </p></td>
    </tr>
    <tr>
        <td valign="top"><strong>Validity</strong></td>
        <td><strong>Whether records are factually correct.</strong>
            <p><u>Problem:</u> <i></i>
            <p></p>
            <p><strong>Recommended Best Practices</strong></p>
            <p>
            <ul>
                <li></li>
                <li></li>
                <li></li>
                <li></li>
            </ul>
            </p></td>
    </tr>
    <tr>
        <td style="valign:top;"><strong>Timeliness</strong></td>
        <td><strong>Whether records are temporally relevant to the intended use (eg. Previously present, now absent).</strong>
            <p><u>Problem:</u> <i></i>
            <p></p>
            <p><strong>Recommended Best Practices</strong></p>
            <p>
            <ul>
                <li></li>
                <li></li>
                <li></li>
                <li></li>
            </ul>
            </p></td>
    </tr>
</table>


Metadata describing the dataset
Guided
Standardised
Comprehensive
Accessible
Simple
Methods (measuring & processing)
QA/QC/curation processes

Meta-attributes describing the data
Accuracy/precision tags
Attribute level standards
Database managed rules, validations, algorithms, data types, etc.
Configuration constraints to manage applicable range/scope – spatial, temporal, taxonomic, non-taxonomic.
Data curation & validation mechanisms

Accuracy & precision
Taxonomic
Spatial
Temporal
Non-taxonomic attributes
Consistency of method application
Standardised formats
Comprehensive & complete

Meta-attributes describing the data
Accuracy/precision tags
Attribute level standards
Database managed rules, validations, algorithms, data types, etc.
Configuration constraints to manage available range/scope.
Data curation mechanisms


And much more …

