Matheus Afonso de Souza jabref WIKI

| Test Case | Input | Expected Output |
|-----------|-------|-----------------|
| 1 | SpecialFieldValue.PRINTED | Toggle print status | 
| 2 | SpecialFieldValue.CLEAR_PRIORITY | No priority information |
| 3 | SpecialFieldValue.PRIORITY_HIGH | Priority high |
| 4 | SpecialFieldValue.PRIORITY_MEDIUM | Priority medium |
| 5 | SpecialFieldValue.PRIORITY_LOW | Priority low |
| 6 | SpecialFieldValue.QUALITY_ASSURED | Toggle quality assured |
| 7 | SpecialFieldValue.CLEAR_RANK | No rank information |
| 8 | SpecialFieldValue.RANK_1 | One star |
| 9 | SpecialFieldValue.RANK_2 | Two starts |
| 10 | SpecialFieldValue.RANK_3 | Three stars |
| 11 | SpecialFieldValue.RANK_4 | Four stars |
| 12 | SpecialFieldValue.RANK_5 | Five stars |
| 13 | SpecialFieldValue.CLEAR_READ_STATUS | No read status information |
| 14 | SpecialFieldValue.READ | Read status read |
| 15 | SpecialFieldValue.SKIMMED | Read status skimmed |
| 16 | SpecialFieldValue.RELEVANT | Toggle relevance |

# Casos de testes elaborados

## SpecialFieldValueViewModelTest
```java
package org.jabref.gui.specialfields;

import org.jabref.logic.l10n.Localization;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;
import org.jabref.model.entry.field.SpecialFieldValue;

public class SpecialFieldValueViewModelTest {
    private static final SpecialFieldValue[] valuesList = {
            SpecialFieldValue.PRINTED,
            SpecialFieldValue.CLEAR_PRIORITY,
            SpecialFieldValue.PRIORITY_HIGH,
            SpecialFieldValue.PRIORITY_MEDIUM,
            SpecialFieldValue.PRIORITY_LOW,
            SpecialFieldValue.QUALITY_ASSURED,
            SpecialFieldValue.CLEAR_RANK,
            SpecialFieldValue.RANK_1,
            SpecialFieldValue.RANK_2,
            SpecialFieldValue.RANK_3,
            SpecialFieldValue.RANK_4,
            SpecialFieldValue.RANK_5,
            SpecialFieldValue.CLEAR_READ_STATUS,
            SpecialFieldValue.READ,
            SpecialFieldValue.SKIMMED,
            SpecialFieldValue.RELEVANT,
    };

    private static final String[] expectedList = {
            "Toggle print status",
            "No priority information",
            "Priority high",
            "Priority medium",
            "Priority low",
            "Toggle quality assured",
            "No rank information",
            "One star",
            "Two stars",
            "Three stars",
            "Four stars",
            "Five stars",
            "No read status information",
            "Read status read",
            "Read status skimmed",
            "Toggle relevance"
    };

    @Test
    public void getToolTipText() {
        for (int i = 0; i < valuesList.length; i++) {
            assertEquals(
                    Localization.lang(expectedList[i]),
                    new SpecialFieldValueViewModel(valuesList[i]).getToolTipText()
            );
        }
    }
}
```
