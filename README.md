JOIN operations are used to combine rows from two or more tables based on a related column between them. An INNER JOIN returns only the rows where there is a match in both tables, effectively filtering out unmatched records. A LEFT JOIN (or LEFT OUTER JOIN) returns all rows from the left table and the matched rows from the right table, with NULL values for unmatched right table rows. A RIGHT JOIN (or RIGHT OUTER JOIN) mirrors the LEFT JOIN by returning all rows from the right table and matched rows from the left, with NULLs for unmatched left table rows. A FULL OUTER JOIN combines the results of both LEFT and RIGHT JOINs, including all rows from both tables with NULLs where matches are absent. A CROSS JOIN produces a Cartesian product of the two tables, generating all possible combinations of rows without any join condition.

/api/reports/users-with-roles: Retrieves a list of users along with their assigned roles, using INNER JOIN to match users with roles through the user_roles table.

/api/reports/users-with-profiles: Fetches users and their profile information (phone, city, country), using LEFT JOIN to include users even if they lack a profile.

/api/reports/roles-right-join: Lists roles and their associated users, using RIGHT JOIN to ensure all roles are included, even those without assigned users.

/api/reports/profiles-full-outer: Provides a combined view of users and profiles, simulating FULL OUTER JOIN to show all users and profiles, including unmatched entries.

/api/reports/user-role-combos: Generates all possible combinations of users and roles, using CROSS JOIN for a Cartesian product.
/api/reports/referrals: Retrieves referral records with details of both referrer and referred users, using INNER JOIN to link referral data with user information.

/api/reports/latest-login: Fetches users and their most recent login details (IP address and timestamp), using LEFT JOIN with a subquery to get the latest login per user.