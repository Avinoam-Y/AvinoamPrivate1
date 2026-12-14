# תוכנית: סיום חדש לסרטון יואב (להרצה מחר, עם אשראי Composio)

## נקודת מוצא
- הסרטון הנוכחי: `video_assets/yoav/yoav_playground_full_37s.mp4` (1920x1080, 24fps).
- שניות 0–22 נשארות כפי שהן (קטעי Kling: ישיבה, התבוננות, אבן, הזמנה, "כן" בעברית).
- להחליף: הסיום הנוכחי (22–37, הופק מקומית ב-LTX) בקטע Kling אחד של 8–10 שניות.

## פריים הפתיחה של הסיום
הפריים האחרון של קטע 2 (יואב יושב, שלושת הילדים עומדים עם הכדור ומסתכלים אליו):
```bash
ffmpeg -y -ss 21.95 -i yoav_playground_full_37s.mp4 -frames:v 1 -q:v 2 start_ending.jpg
```
(צריך להעלות אותו לכתובת ציבורית: בסביבת העבודה של Composio `upload_local_file` נותן קישור ציבורי.)

## הגשה ל-Kling (Composio, FAL_AI_SUBMIT_ASYNC_JOB)
- model_id: `fal-ai/kling-video/v3/pro/image-to-video`
- duration: `"10"` (עם סאונד: 0.168$ לשנייה = 1.68$; התקרה בחשבון המיידי 2$ לקריאה, לכן מקסימום 11 שניות)
- generate_audio: true, cfg_scale 0.5, negative_prompt ברירת מחדל, enable_safety_checker true
- start_image_url: הקישור הציבורי של start_ending.jpg
- prompt (אנגלית, עד 1000 תווים):

Static locked-off camera on a tripod, no camera movement, no zoom, no cuts. Same realistic documentary look, same lighting, same clothes as before. The curly-haired boy in the blue t-shirt stands up from the wooden bench and walks over to the three boys. The boy in the navy t-shirt passes him the soccer ball along the ground; he stops it and passes it back, and all four boys play together, passing the ball between them, laughing and smiling. Natural ambient courtyard sound only, children's laughter, no music, no narration, no text. Everyone stays in frame. Calm, natural, realistic children's movement.

## חיבור (ffmpeg)
1. נרמול הקטע ל-1920x1080, 24fps, אודיו AAC 48k (כמו `n_clip1.mp4`).
2. הקפאת הפריים האחרון לכ-2 שניות: `tpad=stop_mode=clone:stop_duration=2` (ולהאריך את האודיו ב-`apad`).
3. מוזיקה רכה מתחת לסיום (22 שניות ואילך), בעוצמה נמוכה, עם fade-in של 2 שניות ו-fade-out בסוף.
   הערה: המפרט המקורי של הסרטון היה "ללא מוזיקה". לאשר לפני הוספה. מקור חינמי אפשרי: מרחב MusicGen ב-Hugging Face (המכסה החינמית מתאפסת כל 24 שעות), או פס רך שמיוצר ב-ffmpeg.
4. חיבור: `n_clip1.mp4` + `n_clip2_he.mp4` (הגרסה עם הדיבור בעברית) + הסיום החדש → `yoav_playground_final.mp4`.
5. commit ו-push לענף `claude/jolly-tesla-4mxm58`.

## שמירת רצף
אם קבצי העבודה (`n_clip1.mp4`, `n_clip2_he.mp4`) לא זמינים יותר, לחתוך אותם מהסרטון המלא:
```bash
ffmpeg -y -i yoav_playground_full_37s.mp4 -t 22.08 -c copy opening_22s.mp4
```
