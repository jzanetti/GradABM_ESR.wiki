# Synthetic diary

The **Synthetic Diary** section describes the movement of agents, particularly their interactions within shared spaces at various times. The script used to create the diary is located in ``cli/cli_diary.py``.

## Configuration of synthetic diary

Given the absence of extensive research in this area, the diary for each agent is constructed using intuitive reasoning. The configuration file for the diary can be found at ``process/diary/__init__.py``. For instance:

```
DIARY_CFG = {
    "worker": {
        "household": {"weight": 0.25, "time_ranges": [(0, 8), (15, 24)]},
        "travel": {"weight": 0.15, "time_ranges": [(7, 9), (16, 19)]},
        "company": {"weight": 0.4, "time_ranges": [(9, 17)]},
        "supermarket": {"weight": 0.1, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.1, "time_ranges": [(7, 8), (18, 20)]},
    },
    "student": {
        "household": {"weight": 0.3, "time_ranges": [(0, 8), (15, 24)]},
        "school": {"weight": 0.5, "time_ranges": [(9, 15)]},
        "supermarket": {"weight": 0.1, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.1, "time_ranges": [(7, 8), (18, 20)]},
    },
    "default": {
        "household": {"weight": 0.6, "time_ranges": [(0, 24)]},
        "supermarket": {"weight": 0.2, "time_ranges": [(8, 9), (17, 20)]},
        "restaurant": {"weight": 0.2, "time_ranges": [(7, 8), (18, 20)]},
    },
}
```

The configuration keys represent different types of agents (e.g., ``worker``, ``student``, etc.), and the corresponding values denote the types of activities (i.e., where the agent might spend time during a day). Each activity is primarily controlled by two arguments:

- ``weight``: This argument influences the likelihood of an agent engaging in the activity. It’s a relative value, meaning it’s used to determine the probability of an activity when an agent has multiple possible activities at the same time.
- ``time_ranges``: This represents the time window for the activity to occur. For instance, ``(7, 11)`` implies that the agent may engage in the activity between +7:00 and +11:00 of the day.

## Output:

The output columns include the ``id`` representing the individual and their respective locations for each hour within the time span from T+0 to T+24. Here's an illustrative example:

|            | 0          | 1          | 2          | 3          | 4          | 5          | 6          | ...       | 18         | 19         | 20         | 21         | 22         | 23         | id |
|------------|------------|------------|------------|------------|------------|------------|------------|-----------|------------|------------|------------|------------|------------|------------|----|
| 0          | household | household | household | household | household | household | household | ...       | household | household | restaurant | household | household | household | 0  |
| 1          | household | household | household | household | household | household | restaurant | ...       | restaurant | household | household | household | household | household | 1  |
| 2          | household | household | household | household | household | household | household | ...       | supermarket| household | household | household | household | household | 2  |
| 3          | household | household | household | household | household | household | household | ...       | household | restaurant | household | household | supermarket| household | 3  |
| 4          | household | household | household | household | household | household | household | ...       | household | household | household | household | household | household | 4  |

