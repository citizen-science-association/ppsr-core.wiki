The citizen science domain is often criticized for generating data which has limited scientific value.

The PPSR-Core project is attempting to address many of the causal factors and underlying issues in respect to data and metadata associated trust in citizen science data. Whilst many of these issues are not unique to citizen science, they are frequently referenced, usually under the more general descriptor "poor data quality".

#### Factors Affecting Trust in Citizen Science Data

The citizen science domain is often criticized for generating data which has limited scientific value.

The PPSR-Core project is attempting to address many of the causal factors and underlying issues in respect to data and metadata associated trust in citizen science data. Whilst many of these issues are not unique to citizen science, they are frequently referenced, usually under the more general descriptor "poor data quality".

## Factors Affecting Trust in Citizen Science Data

<table>
    <tr>
        <td valign="top"><strong>Accuracy</strong></td>
        <td><strong>How closely a data value for a property represents the real/true value of the property being measured.</strong>
            <p><u>Problem:</u><i>Citizen science data may not contain any metadata at the dataset level or meta-attribute information at the record level to describe accuracy for spatial, temporal, taxonomic and/or other aspects of the data. This makes it difficult for data users to interpret whether the data has been collected consistently or is an accuruate representation of what it is purported to be.</i></p>
            <p><strong>Recommended Best Practices</strong></p>
            <p>
            <ul>
                <li>Application developers should incorporate as many measures as possible into the design of the their systems to minimise opportunities for users to enter inaccurate data. These include but are not limited to:
                <p>Dataset Level Metadata</p></li>
                <ul>
                    <li>Pre-population of fields where possible and appropriate</li>
                    <li>Locking of pre-populated values where only one value is possible (eg. Single species surveys)</li>
                    <li>Pre-population of date, time and co-ordinate fields derived from image metadata</li>
                    <li>Data-type controls for consistent field behaviour</li>
                    <li>Mandatory and optional field controls to ensure that values are recorded for essential fields</li>
                    <li>Validation and value constraints on fields</li>
                    <li>Making fields that should not be edited, non-editable (eg. calculated values)</li>
                    <li>Field level help/tool tips</li>
                    <li>A DQ statement on the median accuracy of data in the dataset for key types of attributes (ie. spatial, temporal, taxonomic (species), and non-taxonomic aspects of the data)</li>
                    <li>Attribute mapping to industry standards in the database</li>
                    <li></li>
                    <li>Data verification/moderation/curation features</li>
                </ul>
                <p>Observational Data Level</p></li>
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

