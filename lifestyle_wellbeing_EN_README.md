
# Lifestyle App Usage and Well-Being Dataset

## Overview

This dataset contains summarized behavioral log data from 420 fictional users of a lifestyle support application. It includes lifestyle behaviors, application usage, self-assessment-style scores, and continued usage labels.

This dataset is entirely fictional and does not represent any real individuals, experiments, devices, or observational records.

---

## Dataset Size

- Number of records: 420
- Each row: One fictional user
- Each column: Features, target variables, or reference labels associated with the user

---

## Column Descriptions

| Column Name | Type | Description |
|---|---|---|
| `user_id` | ID | A unique identifier assigned to each fictional user. |
| `age_group` | Input Feature | The user's age group category. |
| `lifestyle_type` | Reference Label | A reference label representing the user's general lifestyle behavior type. |
| `daily_steps` | Input Feature | The number of steps taken per day. |
| `sleep_hours` | Input Feature | The number of hours spent sleeping per day. |
| `sleep_quality` | Input Feature | A subjective and behavioral measure of sleep quality, on a scale of approximately 0–100. |
| `screen_time` | Input Feature | The amount of time spent using screens per day. |
| `app_open_count` | Input Feature | The number of times the application is opened per day. |
| `health_app_minutes` | Input Feature | The amount of time spent using health management applications. |
| `communication_app_minutes` | Input Feature | The amount of time spent using communication applications. |
| `learning_app_minutes` | Input Feature | The amount of time spent using learning applications. |
| `entertainment_app_minutes` | Input Feature | The amount of time spent using entertainment applications. |
| `notification_count` | Input Feature | The number of notifications received per day. |
| `reply_delay_mean` | Input Feature | The average response delay to notifications or messages, measured in minutes. |
| `activity_regular_score` | Input Feature | A measure of the regularity of daily activity patterns, on a scale of approximately 0–100. |
| `meal_regularity` | Input Feature | A measure of the regularity of meal patterns, on a scale of approximately 0–100. |
| `stress_self_report` | Input Feature | A self-reported measure of stress levels, on a scale of approximately 0–100. |
| `social_interaction_score` | Input Feature | A measure of the frequency of social interactions, on a scale of approximately 0–100. |
| `outdoor_time` | Input Feature | The amount of time spent outdoors, measured in minutes. |
| `exercise_minutes` | Input Feature | The amount of time spent exercising, measured in minutes. |
| `mood_morning` | Input Feature | A measure of mood in the morning, on a scale of approximately 0–100. |
| `mood_evening` | Input Feature | A measure of mood in the evening, on a scale of approximately 0–100. |
| `caffeine_cups` | Input Feature | An estimate of the number of caffeinated beverages consumed per day. |
| `commute_minutes` | Input Feature | The amount of time spent commuting or traveling to work or school, measured in minutes. |
| `work_study_hours` | Input Feature | The amount of time spent working or studying. |
| `weekend_variation` | Input Feature | The difference in lifestyle patterns between weekdays and weekends. |
| `bedtime_variability` | Input Feature | The variability in bedtime, measured in minutes. |
| `location_diversity` | Input Feature | A measure of the diversity of locations visited per day. |
| `mindfulness_minutes` | Input Feature | The amount of time spent on activities such as meditation and relaxation, measured in minutes. |
| `self_care_minutes` | Input Feature | The amount of time spent on self-care activities, measured in minutes. |
| `ai_recommendation_count` | Input Feature | The number of recommendations provided by the AI-assisted application. |
| `recommendation_accept_rate` | Input Feature | The proportion of recommendations that the user accepted. |
| `wearable_usage_minutes` | Input Feature | The amount of time a wearable device was worn or used, measured in minutes. |
| `survey_response_count` | Input Feature | The number of responses submitted to in-app surveys. |
| `loneliness_score` | Input Feature | A measure of perceived loneliness, on a scale of approximately 0–100. |
| `wellbeing_score` | Regression Target | An overall well-being score, on a scale of approximately 0–100. |
| `continued_use` | Classification Target | A label indicating whether the user continued using the application. |

---

## Description of the Reference Label `lifestyle_type`

The `lifestyle_type` column represents broad categories of lifestyle behaviors.

This column is provided as a reference label to help interpret clustering results or dimensionality reduction results. It is not intended to be used as an input feature.

| Label | Description |
|---|---|
| `Active` | A lifestyle characterized by high levels of physical activity and outdoor activities. |
| `Balanced` | A lifestyle characterized by relatively stable patterns of sleep, physical activity, and application usage. |
| `Indoor` | A lifestyle characterized by a high level of indoor activities and screen usage. |
| `Irregular` | A lifestyle characterized by irregular patterns of sleep, meals, and physical activity. |
| `Overloaded` | A lifestyle characterized by a high number of notifications and long working hours, potentially leading to elevated stress levels. |
