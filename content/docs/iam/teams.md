---
title: Teams
---

## Overview

This topic explains how to manage team members, team maintainers, and team permissions in FeatBit (an [open source feature flags](https://www.featbit.co/blogs/Free-and-Open-Source-Feature-Flag-Tools) service).

## Managing members in default Team

Open **IAM → Team** to manage members of the current organization.

![Team page with member emails, names, groups, and actions](../iam/assets/teams/member-list.png)

### Member list

Enter all or part of a member's email address in **Filter by email** to find them.

![Team filtered by Maya's email address](../iam/assets/teams/filter-members-by-email.png)

### Adding a member to the team

1. On the **Team** page, click **Add member**.
2. Enter the member's email address.
3. Select at least one policy or group, then click **Add member**.

![Add team member with the Product group selected](../iam/assets/teams/add-member.webp)

If FeatBit creates a new local account, the **Member added** dialog shows the initial password **only once**. Copy it before clicking **Done**, share it securely with the member, and ask them to change it after signing in. You cannot retrieve it from the member list.

![Member added dialog after copying the initial password, with the password hidden for this example](../iam/assets/teams/member-added-initial-password.webp)

If the account already exists, the member keeps their current sign-in method.

### Reset a member's password

On self-hosted installations, you can reset another member's password if they have a local account that belongs only to this workspace.

You need permission to manage IAM in every organization the member belongs to. If the member is an Administrator in an organization, you must be an Owner of that organization. Owners must change their own passwords from their profile.

On the **Team** page, find the member and select **Manage → Reset password**.

![Manage menu with Reset password and the two options for removing access](../iam/assets/teams/manage-member-menu.webp)

Check the email address and click **Reset password**. The reset applies to all of the member's organizations. Existing sessions can no longer renew their access tokens.

![Confirmation that resetting Maya's password affects all her organizations](../iam/assets/teams/reset-password-confirmation.webp)

Copy the new password before clicking **Done** and share it securely with the member. FeatBit shows it only once.

![Password reset dialog with the new password hidden for this example](../iam/assets/teams/reset-password-success.webp)

### Delete a member from the team

On the **Team** page, open **Manage** next to the member. Select **This organization** to remove access to the current organization or **Entire workspace** to remove access to all organizations in the workspace. Check the scope and click **Remove**.

![Confirmation to remove a member from the current organization](../iam/assets/teams/remove-member-confirmation.webp)

### Update member information

Members can update their own name and email address on the **Profile** page. Edit the account details and click **Save profile**. Members with local accounts can also change their password here.

![Profile page with account details and password settings for a local account](../iam/assets/teams/profile-settings.webp)

## Assign permission policies to a member

On the **Team** page, click **Details** next to the member and open **Direct policies**. Click **Attach policies**, select one or more policies, then click **Attach**.

![Attach policies drawer with Developer selected for Maya](../iam/assets/teams/attach-policies.png)

The policy appears under **Direct policies**. Click **Remove** to detach it from the member.

![Developer policy assigned directly to Maya with Details and Remove actions](../iam/assets/teams/direct-policies.webp)

## Assign a member to a group

Open **Groups** on the member's detail page. Click **Add to groups**, select one or more groups, then click **Add**.

![Add Maya to groups drawer with Engineering selected](../iam/assets/teams/add-member-to-groups.webp)

The **Groups** tab lists the member's groups. Click **Remove** next to a group to remove the member from it.

![Maya belongs to the Product and Engineering groups](../iam/assets/teams/member-groups.webp)

Members inherit the policies of their groups. Open **Inherited policies** to see which group grants each policy. In this example, Maya still has the **Developer** policy through **Engineering** after the direct assignment was removed.

![Inherited policies showing the Developer policy granted through Engineering](../iam/assets/teams/inherited-policies.webp)
