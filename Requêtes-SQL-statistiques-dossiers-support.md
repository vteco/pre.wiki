### Pour le détail des dossiers déjà affectés à un gestionnaire
    select  distinct a.reference, a.first_name, a.last_name, s.estimated_prime, d.archive_number, min(dates.created_at)
    from (
      select
      d1.reference, d1.gestionnaire_id, u.first_name, u.last_name
      from contact_history ch
      inner join dossier d1 on d1.id=ch.dossier_id
      inner join sf_guard_user u on u.id=d1.gestionnaire_id
      where ch.is_treated = 0
      and d1.gestionnaire_id is not null
      union
      select d2.reference, d2.gestionnaire_id, u2.first_name, u2.last_name
      from dossier_file df
      inner join dossier d2 on d2.id=df.dossier_id
      inner join sf_guard_user u2 on u2.id=d2.gestionnaire_id
      where df.file_status='pending'
      and d2.gestionnaire_id is not null) a
    inner join dossier d on d.reference = a.reference
    inner join simulation s on s.id=d.admin_simulation_id
    inner join (
      select dossier_id, created_at from contact_history where is_treated=0
      union 
      select dossier_id, created_at from dossier_file where file_status='pending'
    ) dates on dates.dossier_id=d.id
    group by d.id

### Pour le détail des dossiers non affectés à un gestionnaire
    select  distinct a.reference, null, null, s.estimated_prime, d.archive_number, min(dates.created_at)
      from (
        select
        d1.reference
        from contact_history ch
        inner join dossier d1 on d1.id=ch.dossier_id
        where ch.is_treated = 0
        and d1.gestionnaire_id is null
        union
        select d2.reference
        from dossier_file df
        inner join dossier d2 on d2.id=df.dossier_id
        where df.file_status='pending'
        and d2.gestionnaire_id is null) a
    inner join dossier d on d.reference = a.reference
    inner join simulation s on s.id=d.admin_simulation_id
    inner join (
      select dossier_id, created_at from contact_history where is_treated=0
      union 
      select dossier_id, created_at from dossier_file where file_status='pending'
    ) dates on dates.dossier_id=d.id
    group by d.id



### Pour le nombre de dossiers déjà affectés à un gestionnaire

    select first_name, last_name, count(*)
    from (
      select distinct reference, gestionnaire_id, first_name, last_name
      from (
        select
        d1.reference, d1.gestionnaire_id, u.first_name, u.last_name
        from contact_history ch
        inner join dossier d1 on d1.id=ch.dossier_id
        inner join sf_guard_user u on u.id=d1.gestionnaire_id
        where ch.is_treated = 0
        and d1.gestionnaire_id is not null
        union
        select d2.reference, d2.gestionnaire_id, u2.first_name, u2.last_name
        from dossier_file df
        inner join dossier d2 on d2.id=df.dossier_id
        inner join sf_guard_user u2 on u2.id=d2.gestionnaire_id
        where df.file_status='pending'
        and d2.gestionnaire_id is not null) a
      ) b
    group by gestionnaire_id, first_name, last_name

### Pour le nombre de dossiers non affectés

    select count(*)
    from (
      select distinct reference
      from (
        select
        d1.reference
        from contact_history ch
        inner join dossier d1 on d1.id=ch.dossier_id
        where ch.is_treated = 0
        and d1.gestionnaire_id is null
        union
        select d2.reference
        from dossier_file df
        inner join dossier d2 on d2.id=df.dossier_id
        where df.file_status='pending'
        and d2.gestionnaire_id is null) a
    ) b
