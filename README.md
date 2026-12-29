with all_ads as(
		select 
			f.ad_date, 
			'Facebook' as source,
			fc.campaign_name,
			fa.adset_name,
			f.url_parameters,
			coalesce(f.spend, 0) as spend,
			coalesce(f.impressions, 0) as impressions,
			coalesce(f.reach,0) as reach,
			coalesce(f.clicks,0) as clicks,
			coalesce(f.leads, 0) as leads,
			coalesce(f.value, 0) as value
		from public.facebook_ads_basic_daily AS f
		left join public.facebook_campaign fc 
			on fc.campaign_id = f.campaign_id 
		left join public.facebook_adset fa 
			on fa.adset_id = f.adset_id 
		union all 
	select  
		g.ad_date,
		'Google' as source,
		g.campaign_name,
		g.adset_name,
		g.url_parameters,
		coalesce(g.spend, 0),
		coalesce(g.impressions, 0),
		coalesce(g.reach,0),
		coalesce(g.clicks,0),
		coalesce(g.leads, 0),
		coalesce(g.value, 0)
	from google_ads_basic_daily as g
),
raw_utm as (
select *,
	lower(substring(url_parameters from 'utm_campaign=([^&#]*)')) as utm_raw
	from all_ads
),
prepared as (
	select *,
	 case utm_raw
            when '%d0%b1%d1%80%d0%b5%d0%bd%d0%b4' then 'бренд'
            when '%d1%82%d1%80%d0%b5%d0%bd%d0%b4' then 'тренд'
            when 'nan' then null     
            when '' then null
			else utm_raw
        end as utm_campaign
    from raw_utm
)
select
	ad_date,
	source,
	campaign_name,
	adset_name,
	utm_campaign,
	sum (spend) as total_spend,
	sum (impressions) as total_impressions,
	sum (reach) as total_reach,
	sum (clicks) as total_clicks,
	sum (leads) as total_leads,
	sum (value) as total_value
from prepared
group by
	ad_date,
	source,
	campaign_name,
	adset_name,
	utm_campaign
order by
	ad_date,
	source,
	campaign_name,
	adset_name;
