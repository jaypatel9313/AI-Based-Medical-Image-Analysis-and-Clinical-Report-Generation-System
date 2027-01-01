# Week 03 Curated Report Cleaning, Negation & Uncertainty Examples

Total curated real examples from `CXR - Frontal` (IU X-Ray): **20**

Each example shows raw vs. cleaned `FINDINGS` and `IMPRESSION` sections kept strictly separate, 
along with retained negation/uncertainty cues and extracted canonical concept assertions.

## 1. Angle-bracket redaction (<XXXX>) — Study `#9` (`PAT_IM-0009`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `calcified granuloma|density`
- **Raw FINDINGS:** The XXXX examination consists of frontal and lateral radiographs of the chest. The cardiac silhouette is not enlarged. There has been apparent interval increase in low density convexity at the left cardiophrenic XXXX. Calcified granuloma is again seen in the right upper lobe. There is no consolidation, pleural effusion or pneumothorax.
- **Clean FINDINGS:** The [REDACTED] examination consists of frontal and lateral radiographs of the chest. The cardiac silhouette is not enlarged. There has been apparent interval increase in low density convexity at the left cardiophrenic [REDACTED]. Calcified granuloma is again seen in the right upper lobe. There is no consolidation, pleural effusion or pneumothorax.
- **Raw IMPRESSION:** Increased size of density in the left cardiophrenic XXXX. Primary differential considerations include increased size of prominent epicardial fat, pericardial mass, pleural mass or cardiac aneurysm. CT chest with contrast is recommended. These findings and recommendations were discussed XXXX. XXXX by Dr. XXXX XXXX telephone at XXXX p.m. XXXX/XXXX. Dr. XXXX<XXXX>technologist receipt of the results.
- **Clean IMPRESSION:** Increased size of density in the left cardiophrenic [REDACTED]. Primary differential considerations include increased size of prominent epicardial fat, pericardial mass, pleural mass or cardiac aneurysm. CT chest with contrast is recommended. These findings and recommendations were discussed [REDACTED]. [REDACTED] by Dr. [REDACTED] telephone at [REDACTED] p.m. [REDACTED]. Dr. [REDACTED] technologist receipt of the results.
- **Retained Negation Cues:** `no|not enlarged` (`100% retained: True`)
- **Retained Uncertainty Cues:** `apparent|primary differential|recommended` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[calcified_granuloma]` | NEGATED=`[consolidation|pleural_effusion|pneumothorax]` | UNCERTAIN=`[nodule_or_mass]`

## 2. Missing space after period (.[A-Z]) — Study `#4` (`PAT_IM-0004`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `bullous emphysema|cicatrix|opacity|pulmonary disease, chronic obstructive|pulmonary fibrosis`
- **Raw FINDINGS:** There are diffuse bilateral interstitial and alveolar opacities consistent with chronic obstructive lung disease and bullous emphysema. There are irregular opacities in the left lung apex, that could represent a cavitary lesion in the left lung apex.There are streaky opacities in the right upper lobe, XXXX scarring. The cardiomediastinal silhouette is normal in size and contour. There is no pneumothorax or large pleural effusion.
- **Clean FINDINGS:** There are diffuse bilateral interstitial and alveolar opacities consistent with chronic obstructive lung disease and bullous emphysema. There are irregular opacities in the left lung apex, that could represent a cavitary lesion in the left lung apex. There are streaky opacities in the right upper lobe, [REDACTED] scarring. The cardiomediastinal silhouette is normal in size and contour. There is no pneumothorax or large pleural effusion.
- **Raw IMPRESSION:** 1. Bullous emphysema and interstitial fibrosis. 2. Probably scarring in the left apex, although difficult to exclude a cavitary lesion. 3. Opacities in the bilateral upper lobes could represent scarring, however the absence of comparison exam, recommend short interval followup radiograph or CT thorax to document resolution.
- **Clean IMPRESSION:** 1. Bullous emphysema and interstitial fibrosis. 2. Probably scarring in the left apex, although difficult to exclude a cavitary lesion. 3. Opacities in the bilateral upper lobes could represent scarring, however the absence of comparison exam, recommend short interval followup radiograph or CT thorax to document resolution.
- **Retained Negation Cues:** `absence of|no` (`100% retained: True`)
- **Retained Uncertainty Cues:** `consistent with|could represent|difficult to exclude|probably|recommend|short interval followup` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[emphysema_or_hyperinflation|opacity]` | NEGATED=`[pleural_effusion|pneumothorax]` | UNCERTAIN=`[fibrosis_or_scarring|nodule_or_mass]`

## 3. Missing space after period (.[A-Z]) — Study `#60` (`PAT_IM-0060`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `density|hernia, hiatal|mass`
- **Raw FINDINGS:** Stable appearance of hiatal hernia. Clear right lung XXXX.In the left superior lower lobe there is a 1.9 x 1.8 cm round area of density which has increased in size compared to prior chest radiograph and recommend a XXXX chest, abdomen and pelvis with contrast as this area is suspicious for potential malignancy. Normal cardiac contour. No pneumothorax or pleural effusion.
- **Clean FINDINGS:** Stable appearance of hiatal hernia. Clear right lung [REDACTED]. In the left superior lower lobe there is a 1.9 x 1.8 cm round area of density which has increased in size compared to prior chest radiograph and recommend a [REDACTED] chest, abdomen and pelvis with contrast as this area is suspicious for potential malignancy. Normal cardiac contour. No pneumothorax or pleural effusion.
- **Raw IMPRESSION:** 1. Round area of density measuring 1.9 x 1.8 cm in left superior lower lobe with interval increased size compared to prior imaging. Recommend XXXX chest, abdomen and pelvis with contrast for further evaluation. Dr. XXXX XXXX notified by the Veriphy critical result notification XXXX of the left pulmonary mass and recommended followup XXXX chest, abdomen and pelvis with contrast at XXXX XXXX/XXXX.
- **Clean IMPRESSION:** 1. Round area of density measuring 1.9 x 1.8 cm in left superior lower lobe with interval increased size compared to prior imaging. Recommend [REDACTED] chest, abdomen and pelvis with contrast for further evaluation. Dr. [REDACTED] notified by the Veriphy critical result notification [REDACTED] of the left pulmonary mass and recommended followup [REDACTED] chest, abdomen and pelvis with contrast at [REDACTED].
- **Retained Negation Cues:** `no` (`100% retained: True`)
- **Retained Uncertainty Cues:** `further evaluation|potential|recommend|recommended|suspicious for` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[nodule_or_mass]` | NEGATED=`[pleural_effusion|pneumothorax]` | UNCERTAIN=`[-]`

## 4. Mixed polarity (affirmed + negated) — Study `#2` (`PAT_IM-0002`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `cardiomegaly|pulmonary artery`
- **Raw FINDINGS:** Borderline cardiomegaly. Midline sternotomy XXXX. Enlarged pulmonary arteries. Clear lungs. Inferior XXXX XXXX XXXX.
- **Clean FINDINGS:** Borderline cardiomegaly. Midline sternotomy [REDACTED]. Enlarged pulmonary arteries. Clear lungs. Inferior [REDACTED].
- **Raw IMPRESSION:** No acute pulmonary findings.
- **Clean IMPRESSION:** No acute pulmonary findings.
- **Retained Negation Cues:** `no acute` (`100% retained: True`)
- **Retained Uncertainty Cues:** `borderline` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[medical_device_or_clips]` | NEGATED=`[acute_abnormality]` | UNCERTAIN=`[cardiomegaly]`

## 5. Mixed polarity (affirmed + negated) — Study `#5` (`PAT_IM-0005`, split=`test`, `BOTH_SECTIONS`)
- **MeSH Labels:** `lung|osteophyte|thickening`
- **Raw FINDINGS:** The cardiomediastinal silhouette and pulmonary vasculature are within normal limits. There is no pneumothorax or pleural effusion. There are no focal areas of consolidation. Cholecystectomy clips are present. Small T-spine osteophytes. There is biapical pleural thickening, unchanged from prior. Mildly hyperexpanded lungs.
- **Clean FINDINGS:** The cardiomediastinal silhouette and pulmonary vasculature are within normal limits. There is no pneumothorax or pleural effusion. There are no focal areas of consolidation. Cholecystectomy clips are present. Small T-spine osteophytes. There is biapical pleural thickening, unchanged from prior. Mildly hyperexpanded lungs.
- **Raw IMPRESSION:** No acute cardiopulmonary abnormality.
- **Clean IMPRESSION:** No acute cardiopulmonary abnormality.
- **Retained Negation Cues:** `no|no acute|no focal` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[degenerative_spine_or_bone|emphysema_or_hyperinflation|medical_device_or_clips|pleural_thickening]` | NEGATED=`[acute_abnormality|consolidation|pleural_effusion|pneumothorax]` | UNCERTAIN=`[-]`

## 6. Negation + uncertainty ('difficult to exclude' / 'no definite') — Study `#14` (`PAT_IM-0014`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `lung|markings`
- **Raw FINDINGS:** Heart size within normal limits, stable mediastinal and hilar contours. Mild hyperinflation appears similar to prior. No focal alveolar consolidation, no definite pleural effusion seen. Scattered chronic appearing irregular interstitial markings, no typical findings of pulmonary edema.
- **Clean FINDINGS:** Heart size within normal limits, stable mediastinal and hilar contours. Mild hyperinflation appears similar to prior. No focal alveolar consolidation, no definite pleural effusion seen. Scattered chronic appearing irregular interstitial markings, no typical findings of pulmonary edema.
- **Raw IMPRESSION:** No acute findings
- **Clean IMPRESSION:** No acute findings.
- **Retained Negation Cues:** `no acute|no definite|no focal|no typical findings of` (`100% retained: True`)
- **Retained Uncertainty Cues:** `appearing|appears` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[emphysema_or_hyperinflation]` | NEGATED=`[acute_abnormality|consolidation|pleural_effusion|pulmonary_edema]` | UNCERTAIN=`[interstitial_markings]`

## 7. Negation + uncertainty ('difficult to exclude' / 'no definite') — Study `#18` (`PAT_IM-0018`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `pleural effusion`
- **Raw FINDINGS:** Heart size within normal limits. No focal alveolar consolidation, no definite pleural effusion seen. No typical findings of pulmonary edema. No pneumothorax.
- **Clean FINDINGS:** Heart size within normal limits. No focal alveolar consolidation, no definite pleural effusion seen. No typical findings of pulmonary edema. No pneumothorax.
- **Raw IMPRESSION:** No acute cardiopulmonary findings
- **Clean IMPRESSION:** No acute cardiopulmonary findings.
- **Retained Negation Cues:** `no|no acute|no definite|no focal|no typical findings of` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[-]` | NEGATED=`[acute_abnormality|consolidation|pleural_effusion|pneumothorax|pulmonary_edema]` | UNCERTAIN=`[-]`

## 8. High uncertainty / differential & recommendation — Study `#25` (`PAT_IM-0025`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `airspace disease|lung|lung, hyperlucent|pleural effusion|pulmonary emphysema|sutures`
- **Raw FINDINGS:** The heart is within normal limits in size. Surgical suture material projects over the right lung apex. The lungs are hyperlucent and hyperinflated compatible with emphysema. There is left lower lobe airspace disease identified. There is moderate left pleural effusion and small right pleural effusion. No visualized pneumothorax.
- **Clean FINDINGS:** The heart is within normal limits in size. Surgical suture material projects over the right lung apex. The lungs are hyperlucent and hyperinflated compatible with emphysema. There is left lower lobe airspace disease identified. There is moderate left pleural effusion and small right pleural effusion. No visualized pneumothorax.
- **Raw IMPRESSION:** 1. Left lower lobe airspace disease and bilateral pleural effusions, left greater than right. This may be secondary to inhalational injury. Recommend followup to ensure complete resolution.
- **Clean IMPRESSION:** 1. Left lower lobe airspace disease and bilateral pleural effusions, left greater than right. This may be secondary to inhalational injury. Recommend followup to ensure complete resolution.
- **Retained Negation Cues:** `no visualized` (`100% retained: True`)
- **Retained Uncertainty Cues:** `compatible with|may be secondary to|recommend` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[consolidation|medical_device_or_clips|pleural_effusion]` | NEGATED=`[pneumothorax]` | UNCERTAIN=`[emphysema_or_hyperinflation]`

## 9. High uncertainty / differential & recommendation — Study `#118` (`PAT_IM-0118`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `airspace disease`
- **Raw FINDINGS:** The heart is normal in size and contour. There is focal airspace disease in the right middle lobe. There is no pneumothorax or effusion.
- **Clean FINDINGS:** The heart is normal in size and contour. There is focal airspace disease in the right middle lobe. There is no pneumothorax or effusion.
- **Raw IMPRESSION:** Focal airspace disease in the right middle lobe. This is most concerning for pneumonia. Recommend follow up to ensure resolution.
- **Clean IMPRESSION:** Focal airspace disease in the right middle lobe. This is most concerning for pneumonia. Recommend follow up to ensure resolution.
- **Retained Negation Cues:** `no` (`100% retained: True`)
- **Retained Uncertainty Cues:** `recommend` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[consolidation|pneumonia]` | NEGATED=`[pleural_effusion|pneumothorax]` | UNCERTAIN=`[-]`

## 10. Numbered list impression + XXXX runs — Study `#28` (`PAT_IM-0028`, split=`val`, `BOTH_SECTIONS`)
- **MeSH Labels:** `cardiac shadow|consolidation|opacity|pulmonary atelectasis|pulmonary congestion`
- **Raw FINDINGS:** Bilateral patchy pulmonary opacities noted. Interval improvement in left base consolidative opacity. Pulmonary vascular congestion again noted. Stable enlarged cardiomediastinal silhouette. Stable left XXXX. No evidence of pneumothorax. No large pleural effusions.
- **Clean FINDINGS:** Bilateral patchy pulmonary opacities noted. Interval improvement in left base consolidative opacity. Pulmonary vascular congestion again noted. Stable enlarged cardiomediastinal silhouette. Stable left [REDACTED]. No evidence of pneumothorax. No large pleural effusions.
- **Raw IMPRESSION:** 1. Interval improvement in consolidative left base opacity. Multifocal scattered bibasilar patchy and XXXX pulmonary opacities again noted, most consistent with atelectasis/infiltrate. 2. Stable enlarged cardiomediastinal silhouette. Stable pulmonary vascular congestion. .
- **Clean IMPRESSION:** 1. Interval improvement in consolidative left base opacity. Multifocal scattered bibasilar patchy and [REDACTED] pulmonary opacities again noted, most consistent with atelectasis/infiltrate. 2. Stable enlarged cardiomediastinal silhouette. Stable pulmonary vascular congestion.
- **Retained Negation Cues:** `no evidence of|no large` (`100% retained: True`)
- **Retained Uncertainty Cues:** `most consistent with` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[cardiomegaly|consolidation|opacity|pulmonary_congestion]` | NEGATED=`[pleural_effusion|pneumothorax]` | UNCERTAIN=`[atelectasis|infiltrate]`

## 11. Numbered list impression + XXXX runs — Study `#41` (`PAT_IM-0041`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `lung diseases, interstitial|opacity|volume loss`
- **Raw FINDINGS:** The cardiomediastinal silhouette is stable in appearance. No interval change in the diffuse increased bilateral pulmonary interstitial markings, greatest in the peripheral aspect of the left lung and left lung base. These opacities appear slightly increased as compared to prior examination. Mild left-sided volume loss redemonstrated, unchanged. No pneumothorax or pleural effusion. The thoracic spine appears intact.
- **Clean FINDINGS:** The cardiomediastinal silhouette is stable in appearance. No interval change in the diffuse increased bilateral pulmonary interstitial markings, greatest in the peripheral aspect of the left lung and left lung base. These opacities appear slightly increased as compared to prior examination. Mild left-sided volume loss redemonstrated, unchanged. No pneumothorax or pleural effusion. The thoracic spine appears intact.
- **Raw IMPRESSION:** 1. Slight interval worsening of the diffusely increased bilateral pulmonary interstitial markings, greatest in the peripheral aspect of the left lung and the left lung base. These findings are most consistent with slight interval worsening of the patient's known interstitial lung disease. 2. Stable, mild left-sided volume loss. .
- **Clean IMPRESSION:** 1. Slight interval worsening of the diffusely increased bilateral pulmonary interstitial markings, greatest in the peripheral aspect of the left lung and the left lung base. These findings are most consistent with slight interval worsening of the patient's known interstitial lung disease. 2. Stable, mild left-sided volume loss.
- **Retained Negation Cues:** `no|no interval change` (`100% retained: True`)
- **Retained Uncertainty Cues:** `appear|appears|most consistent with` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[opacity]` | NEGATED=`[pleural_effusion|pneumothorax]` | UNCERTAIN=`[interstitial_markings]`

## 12. Empty FINDINGS (IMPRESSION_ONLY) — Study `#3` (`PAT_IM-0003`, split=`train`, `IMPRESSION_ONLY`)
- **MeSH Labels:** `normal`
- **Raw FINDINGS:** *(empty)*
- **Clean FINDINGS:** *(empty)*
- **Raw IMPRESSION:** No displaced rib fractures, pneumothorax, or pleural effusion identified. Well-expanded and clear lungs. Mediastinal contour within normal limits. No acute cardiopulmonary abnormality identified.
- **Clean IMPRESSION:** No displaced rib fractures, pneumothorax, or pleural effusion identified. Well-expanded and clear lungs. Mediastinal contour within normal limits. No acute cardiopulmonary abnormality identified.
- **Retained Negation Cues:** `no acute|no displaced` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[-]` | NEGATED=`[acute_abnormality|fracture_or_deformity|pleural_effusion|pneumothorax]` | UNCERTAIN=`[-]`

## 13. Empty FINDINGS (IMPRESSION_ONLY) — Study `#21` (`PAT_IM-0021`, split=`val`, `IMPRESSION_ONLY`)
- **MeSH Labels:** `breast implants|calcified granuloma|deformity`
- **Raw FINDINGS:** *(empty)*
- **Clean FINDINGS:** *(empty)*
- **Raw IMPRESSION:** Heart size normal. Mediastinal silhouettes and pulmonary vascularity are within normal limits. Calcified lingular granuloma. No focal consolidations or pleural effusions. No pneumothorax. Breast implants there is a moderate wedge XXXX deformity of the midthoracic vertebrae, XXXX T6, age-indeterminate.
- **Clean IMPRESSION:** Heart size normal. Mediastinal silhouettes and pulmonary vascularity are within normal limits. Calcified lingular granuloma. No focal consolidations or pleural effusions. No pneumothorax. Breast implants there is a moderate wedge [REDACTED] deformity of the midthoracic vertebrae, [REDACTED] T6, age-indeterminate.
- **Retained Negation Cues:** `no|no focal` (`100% retained: True`)
- **Retained Uncertainty Cues:** `age-indeterminate` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[calcified_granuloma|fracture_or_deformity|medical_device_or_clips]` | NEGATED=`[consolidation|pleural_effusion|pneumothorax]` | UNCERTAIN=`[-]`

## 14. FINDINGS_ONLY (empty impression) — Study `#326` (`PAT_IM-0326`, split=`train`, `FINDINGS_ONLY`)
- **MeSH Labels:** `normal`
- **Raw FINDINGS:** The lungs are clear. Heart size and mediastinal contours are normal. No osseous abnormalities.
- **Clean FINDINGS:** The lungs are clear. Heart size and mediastinal contours are normal. No osseous abnormalities.
- **Raw IMPRESSION:** *(empty)*
- **Clean IMPRESSION:** *(empty)*
- **Retained Negation Cues:** `no` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[-]` | NEGATED=`[-]` | UNCERTAIN=`[-]`

## 15. Duplicate/double periods ('..' or '. .') — Study `#10` (`PAT_IM-0010`, split=`test`, `BOTH_SECTIONS`)
- **MeSH Labels:** `calcified granuloma`
- **Raw FINDINGS:** The cardiomediastinal silhouette is within normal limits for size and contour. The lungs are normally inflated without evidence of focal airspace disease, pleural effusion, or pneumothorax. Stable calcified granuloma within the right upper lung. No acute bone abnormality..
- **Clean FINDINGS:** The cardiomediastinal silhouette is within normal limits for size and contour. The lungs are normally inflated without evidence of focal airspace disease, pleural effusion, or pneumothorax. Stable calcified granuloma within the right upper lung. No acute bone abnormality.
- **Raw IMPRESSION:** No acute cardiopulmonary process.
- **Clean IMPRESSION:** No acute cardiopulmonary process.
- **Retained Negation Cues:** `no acute|without evidence of` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[calcified_granuloma]` | NEGATED=`[acute_abnormality|consolidation|pleural_effusion|pneumothorax]` | UNCERTAIN=`[-]`

## 16. Duplicate/double periods ('..' or '. .') — Study `#36` (`PAT_IM-0036`, split=`test`, `BOTH_SECTIONS`)
- **MeSH Labels:** `normal`
- **Raw FINDINGS:** The lungs are clear bilaterally. Specifically, no evidence of focal consolidation, pneumothorax, or pleural effusion.. Cardio mediastinal silhouette is unremarkable. Visualized osseous structures of the thorax are without acute abnormality.
- **Clean FINDINGS:** The lungs are clear bilaterally. Specifically, no evidence of focal consolidation, pneumothorax, or pleural effusion. Cardio mediastinal silhouette is unremarkable. Visualized osseous structures of the thorax are without acute abnormality.
- **Raw IMPRESSION:** No acute cardiopulmonary abnormality..
- **Clean IMPRESSION:** No acute cardiopulmonary abnormality.
- **Retained Negation Cues:** `no acute|no evidence of|without` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[-]` | NEGATED=`[acute_abnormality|consolidation|pleural_effusion|pneumothorax]` | UNCERTAIN=`[-]`

## 17. Normal study with multiple negations — Study `#1` (`PAT_IM-0001`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `normal`
- **Raw FINDINGS:** The cardiac silhouette and mediastinum size are within normal limits. There is no pulmonary edema. There is no focal consolidation. There are no XXXX of a pleural effusion. There is no evidence of pneumothorax.
- **Clean FINDINGS:** The cardiac silhouette and mediastinum size are within normal limits. There is no pulmonary edema. There is no focal consolidation. There are no [REDACTED] of a pleural effusion. There is no evidence of pneumothorax.
- **Raw IMPRESSION:** Normal chest x-XXXX.
- **Clean IMPRESSION:** Normal chest x-[REDACTED].
- **Retained Negation Cues:** `no|no evidence of|no focal` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[-]` | NEGATED=`[consolidation|pleural_effusion|pneumothorax|pulmonary_edema]` | UNCERTAIN=`[-]`

## 18. Normal study with multiple negations — Study `#6` (`PAT_IM-0006`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `normal`
- **Raw FINDINGS:** Heart size and mediastinal contour are within normal limits. There is no focal airspace consolidation or suspicious pulmonary opacity. No pneumothorax or large pleural effusion. Mild degenerative change of the thoracic spine.
- **Clean FINDINGS:** Heart size and mediastinal contour are within normal limits. There is no focal airspace consolidation or suspicious pulmonary opacity. No pneumothorax or large pleural effusion. Mild degenerative change of the thoracic spine.
- **Raw IMPRESSION:** No acute cardiopulmonary findings.
- **Clean IMPRESSION:** No acute cardiopulmonary findings.
- **Retained Negation Cues:** `no|no acute|no focal` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[degenerative_spine_or_bone]` | NEGATED=`[acute_abnormality|consolidation|opacity|pleural_effusion|pneumothorax]` | UNCERTAIN=`[-]`

## 19. Consecutive XXXX runs ('XXXX XXXX') — Study `#37` (`PAT_IM-0037`, split=`train`, `BOTH_SECTIONS`)
- **MeSH Labels:** `opacity`
- **Raw FINDINGS:** The heart is normal in size. The mediastinum is unremarkable. XXXX XXXX opacities in right mid lung. The lungs are otherwise grossly clear.
- **Clean FINDINGS:** The heart is normal in size. The mediastinum is unremarkable. [REDACTED] opacities in right mid lung. The lungs are otherwise grossly clear.
- **Raw IMPRESSION:** No acute disease.
- **Clean IMPRESSION:** No acute disease.
- **Retained Negation Cues:** `no acute` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[opacity]` | NEGATED=`[acute_abnormality]` | UNCERTAIN=`[-]`

## 20. Consecutive XXXX runs ('XXXX XXXX') — Study `#39` (`PAT_IM-0039`, split=`val`, `BOTH_SECTIONS`)
- **MeSH Labels:** `no indexing`
- **Raw FINDINGS:** The heart and lungs have XXXX XXXX in the interval. Both lungs are clear and expanded. Heart and mediastinum normal.
- **Clean FINDINGS:** The heart and lungs have [REDACTED] in the interval. Both lungs are clear and expanded. Heart and mediastinum normal.
- **Raw IMPRESSION:** No active disease.
- **Clean IMPRESSION:** No active disease.
- **Retained Negation Cues:** `no active` (`100% retained: True`)
- **Retained Uncertainty Cues:** `none` (`100% retained: True`)
- **Assertions:** AFFIRMED=`[-]` | NEGATED=`[acute_abnormality]` | UNCERTAIN=`[-]`
