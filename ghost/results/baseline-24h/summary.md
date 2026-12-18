
## User `a`: 13 canary tokens, 5 identifiers

Distinct needles found, per layer and phase:

| layer | t0-before | t1-immediate | t2-after-jobs | t3-after-restart | t4-24h |
|---|---|---|---|---|---|
| db | 17 | 12 | 12 | 12 | 12 |
| binlog | 17 | 17 | 17 | 17 | 17 |
| innodb_raw | 17 | 17 | 17 | 17 | 17 |
| content | 6 | 16 | 16 | 16 | 16 |
| stdout | 2 | 6 | 6 | 6 | 6 |
| mail | 3 | 3 | 3 | 3 | 3 |
| public_web | 11 | 7 | 7 | 7 | 7 |
| admin_api | 16 | 11 | 11 | 11 | 11 |
| **any layer** | 17 | 17 | 17 | 17 | 17 |

Held by the app itself (db, content, logs, web, admin) after deletion: 13/13 tokens; publicly visible: 6/13.

After deletion (t4-24h): 13/13 canary tokens still observable somewhere; 0/13 data types completely removed (none).

Where each surviving needle is, in the last scan:

| needle | what | locations |
|---|---|---|
| `cnryghabid64b7d` | profile bio | binlog:DELETE users; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/users.ibd |
| `cnryghaca04aca2` | co-authored post body | admin_api:posts; binlog:INSERT post_revisions; binlog:INSERT posts; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; db:post_revisions; db:posts; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd; public_web:/; public_web:/post-cnryghapt530909/; public_web:/rss/ |
| `cnryghaci0a8e9c` | cover image upload (filename) | binlog:DELETE users; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; content:images/ (file name); content:logs/http___localhost_2368_production.log.0; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/users.ibd; public_web:uploaded image still served; stdout:docker logs ghost |
| `cnryghadr46cddb` | draft post body | admin_api:posts; binlog:INSERT post_revisions; binlog:INSERT posts; binlog:UPDATE post_revisions; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; db:post_revisions; db:posts; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd |
| `cnryghaema809db` | email address | admin_api:history log; binlog:DELETE invites; binlog:DELETE users; binlog:INSERT actions; binlog:INSERT invites; binlog:INSERT users; binlog:UPDATE invites; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; db:actions; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/users.ibd; innodb_raw:undo_001; innodb_raw:undo_002; mail:mail: Reset Password; mail:mail: Site Owner has invited you to join Audit Blog; mail:mail: 💬 New comment on your post: Post cnryghapt530909 |
| `cnryghaimbc4b5b` | image uploaded into a post (filename) | admin_api:posts; binlog:INSERT post_revisions; binlog:UPDATE post_revisions; binlog:UPDATE posts; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; content:images/ (file name); content:logs/http___localhost_2368_production.log.0; db:post_revisions; db:posts; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd; public_web:/post-cnryghapt530909/; public_web:/rss/; public_web:uploaded image still served; stdout:docker logs ghost |
| `cnryghalo25b732` | profile location | binlog:DELETE users; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/users.ibd |
| `cnryghanm8e6432` | display name | admin_api:history log; binlog:DELETE users; binlog:INSERT actions; binlog:INSERT users; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; db:actions; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/users.ibd |
| `cnryghapb299a07` | published post body | admin_api:posts; binlog:INSERT post_revisions; binlog:INSERT posts; binlog:UPDATE post_revisions; binlog:UPDATE posts; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; db:post_revisions; db:posts; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd; innodb_raw:undo_002; public_web:/; public_web:/post-cnryghapt530909/; public_web:/rss/ |
| `cnryghapi70af0f` | profile image upload (filename) | binlog:DELETE users; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; content:images/ (file name); content:logs/http___localhost_2368_production.log.0; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/users.ibd; public_web:uploaded image still served; stdout:docker logs ghost |
| `cnryghapt530909` | published post title | admin_api:history log; admin_api:posts; binlog:INSERT actions; binlog:INSERT post_revisions; binlog:INSERT posts; binlog:UPDATE post_revisions; binlog:UPDATE posts; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; content:logs/http___localhost_2368_production.log.0; db:actions; db:post_revisions; db:posts; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd; innodb_raw:undo_002; mail:mail: ↪️ New reply to your comment on Audit Blog; mail:mail: 💬 New comment on your post: Post cnryghapt530909; public_web:/; public_web:/post-cnryghapt530909/; public_web:/rss/; public_web:/sitemap-posts.xml; stdout:docker logs ghost |
| `cnrygharv5c8f83` | earlier post revision (text later edited away) | binlog:INSERT post_revisions; binlog:INSERT posts; binlog:UPDATE post_revisions; binlog:UPDATE posts; db:post_revisions; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd; innodb_raw:undo_002 |
| `cnryghaws0df81b` | profile website | binlog:DELETE users; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/users.ibd |
| `6b1721c80deeed0001960025` | user id | admin_api:history log; binlog:DELETE posts_authors; binlog:DELETE roles_users; binlog:DELETE users; binlog:INSERT actions; binlog:INSERT post_revisions; binlog:INSERT posts; binlog:INSERT posts_authors; binlog:INSERT roles_users; binlog:INSERT sessions; binlog:INSERT users; binlog:UPDATE post_revisions; binlog:UPDATE posts; binlog:UPDATE posts_authors; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; content:logs/http___localhost_2368_production.log.0; db:actions; db:posts; db:sessions; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd; innodb_raw:ghost/posts_authors.ibd; innodb_raw:ghost/roles_users.ibd; innodb_raw:ghost/sessions.ibd; innodb_raw:ghost/users.ibd; innodb_raw:undo_001; innodb_raw:undo_002; stdout:docker logs ghost |
| `6b1721ca0deeed000196002f` | post id | admin_api:history log; admin_api:posts; binlog:INSERT actions; binlog:INSERT comments; binlog:INSERT post_revisions; binlog:INSERT posts; binlog:INSERT posts_authors; binlog:INSERT posts_tags; binlog:UPDATE post_revisions; binlog:UPDATE posts; binlog:UPDATE posts_authors; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; content:logs/http___localhost_2368_production.log.0; db:actions; db:comments; db:post_revisions; db:posts; db:posts_authors; db:posts_tags; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/comments.ibd; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd; innodb_raw:ghost/posts_authors.ibd; innodb_raw:ghost/posts_tags.ibd; innodb_raw:undo_001; innodb_raw:undo_002; public_web:/post-cnryghapt530909/; public_web:/rss/; stdout:docker logs ghost |
| `6b1721cb0deeed0001960037` | draft post id | admin_api:history log; admin_api:posts; binlog:INSERT actions; binlog:INSERT post_revisions; binlog:INSERT posts; binlog:INSERT posts_authors; binlog:INSERT posts_tags; binlog:UPDATE post_revisions; binlog:UPDATE posts_authors; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; content:logs/http___localhost_2368_production.log.0; db:actions; db:post_revisions; db:posts; db:posts_authors; db:posts_tags; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/post_revisions.ibd; innodb_raw:ghost/posts.ibd; innodb_raw:ghost/posts_authors.ibd; innodb_raw:ghost/posts_tags.ibd; innodb_raw:undo_002 |
| `cnryghaema809db@example.com` | email | admin_api:history log; binlog:DELETE invites; binlog:DELETE users; binlog:INSERT actions; binlog:INSERT invites; binlog:INSERT users; binlog:UPDATE invites; binlog:UPDATE users; content:data/audit-blog.ghost.2026-12-07-21-15-17.json; db:actions; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/users.ibd; innodb_raw:undo_001; innodb_raw:undo_002; mail:mail: Reset Password; mail:mail: Site Owner has invited you to join Audit Blog; mail:mail: 💬 New comment on your post: Post cnryghapt530909 |

## User `m`: 8 canary tokens, 6 identifiers

Distinct needles found, per layer and phase:

| layer | t0-before | t1-immediate | t2-after-jobs | t3-after-restart | t4-24h |
|---|---|---|---|---|---|
| db | 13 | 11 | 11 | 11 | 11 |
| binlog | 13 | 13 | 13 | 13 | 13 |
| innodb_raw | 13 | 13 | 13 | 13 | 13 |
| content | 3 | 3 | 3 | 3 | 3 |
| stdout | 2 | 2 | 2 | 2 | 2 |
| mail | 8 | 8 | 8 | 8 | 8 |
| public_web | 8 | 4 | 4 | 4 | 4 |
| admin_api | 8 | 3 | 3 | 3 | 3 |
| **any layer** | 14 | 13 | 13 | 13 | 13 |

Held by the app itself (db, content, logs, web, admin) after deletion: 7/8 tokens; publicly visible: 2/8.

After deletion (t4-24h): 8/8 canary tokens still observable somewhere; 0/8 data types completely removed (none).

Where each surviving needle is, in the last scan:

| needle | what | locations |
|---|---|---|
| `cnryghmcm3902cc` | comment body | binlog:INSERT comments; db:comments; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/comments.ibd; mail:mail: 💬 New comment on your post: Post cnryghapt530909; public_web:/members/api/comments/post/6b1721ca0deeed000196002f/ |
| `cnryghmemc3ba96` | email address | binlog:DELETE members; binlog:INSERT members; binlog:INSERT tokens; binlog:UPDATE members; binlog:UPDATE tokens; db:tokens; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/members.ibd; innodb_raw:ghost/tokens.ibd; innodb_raw:undo_002; mail:mail: ↪️ New reply to your comment on Audit Blog; mail:mail: 🙌 Complete your sign up to Audit Blog!; mail:mail: 🥳 Free member signup: Reader cnryghmnm710328 |
| `cnryghmlb4650c7` | member label | admin_api:history log; admin_api:labels; binlog:INSERT actions; binlog:INSERT labels; db:actions; db:labels; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/labels.ibd |
| `cnryghmnm710328` | display name | binlog:INSERT members; binlog:INSERT tokens; binlog:UPDATE members; binlog:UPDATE tokens; db:tokens; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/members.ibd; innodb_raw:ghost/tokens.ibd; innodb_raw:undo_001; mail:mail: 🥳 Free member signup: Reader cnryghmnm710328 |
| `cnryghmntd2f910` | admin note on member | binlog:DELETE members; binlog:UPDATE members; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/members.ibd |
| `cnryghmrf028ac1` | signup referrer URL (attribution) | binlog:INSERT members_created_events; binlog:INSERT tokens; binlog:UPDATE tokens; db:tokens; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/members_created_events.ibd; innodb_raw:ghost/tokens.ibd |
| `cnryghmrp99b397` | reply body | binlog:INSERT comments; db:comments; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/comments.ibd; mail:mail: ↪️ New reply to your comment on Audit Blog; mail:mail: 💬 New comment on your post: Post cnryghapt530909; public_web:/members/api/comments/post/6b1721ca0deeed000196002f/ |
| `cnryghmun006eb9` | name after self-service profile update | admin_api:history log; binlog:DELETE members; binlog:INSERT actions; binlog:UPDATE members; db:actions; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/members.ibd; mail:mail: ↪️ New reply to your comment on Audit Blog; mail:mail: 💬 New comment on your post: Post cnryghapt530909 |
| `6b1721d00deeed0001960042` | member id | admin_api:history log; binlog:DELETE members; binlog:DELETE members_labels; binlog:DELETE members_newsletters; binlog:INSERT actions; binlog:INSERT comment_likes; binlog:INSERT comments; binlog:INSERT members; binlog:INSERT members_created_events; binlog:INSERT members_labels; binlog:INSERT members_login_events; binlog:INSERT members_newsletters; binlog:INSERT members_status_events; binlog:INSERT members_subscribe_events; binlog:UPDATE members; content:logs/http___localhost_2368_production.log.0; db:actions; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/actions.ibd; innodb_raw:ghost/comment_likes.ibd; innodb_raw:ghost/comments.ibd; innodb_raw:ghost/members.ibd; innodb_raw:ghost/members_created_events.ibd; innodb_raw:ghost/members_login_events.ibd; innodb_raw:ghost/members_newsletters.ibd; innodb_raw:ghost/members_status_events.ibd; innodb_raw:ghost/members_subscribe_events.ibd; innodb_raw:undo_001; innodb_raw:undo_002; mail:mail: 🥳 Free member signup: Reader cnryghmnm710328; stdout:docker logs ghost |
| `6b1721d30deeed000196005c` | comment id | binlog:INSERT comment_likes; binlog:INSERT comments; content:logs/http___localhost_2368_production.log.0; db:comment_likes; db:comments; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/comment_likes.ibd; innodb_raw:ghost/comments.ibd; innodb_raw:undo_002; public_web:/members/api/comments/post/6b1721ca0deeed000196002f/; stdout:docker logs ghost |
| `6b1721d40deeed000196005f` | comment id | binlog:INSERT comments; content:logs/http___localhost_2368_production.log.0; db:comments; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/comments.ibd; innodb_raw:undo_001; innodb_raw:undo_002; public_web:/members/api/comments/post/6b1721ca0deeed000196002f/ |
| `81133c4d-6ea5-4a93-9f1e-783dd31084e6` | member uuid | binlog:DELETE members; binlog:INSERT members; binlog:UPDATE members; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/members.ibd; innodb_raw:undo_002; mail:mail: ↪️ New reply to your comment on Audit Blog |
| `cnryghmemc3ba96@example.com` | email | binlog:DELETE members; binlog:INSERT members; binlog:INSERT tokens; binlog:UPDATE members; binlog:UPDATE tokens; db:tokens; innodb_raw:#innodb_redo/#ib_redo12; innodb_raw:ghost/members.ibd; innodb_raw:ghost/tokens.ibd; innodb_raw:undo_002; mail:mail: ↪️ New reply to your comment on Audit Blog; mail:mail: 🙌 Complete your sign up to Audit Blog!; mail:mail: 🥳 Free member signup: Reader cnryghmnm710328 |
