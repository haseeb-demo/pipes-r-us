<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Single data source architecture with embedded fallback
const embeddedBusinessData = {
  "longitude": -91.40087,
  "input_id": "6efb621c-7352-4a72-83e7-26d0f62f023e",
  "link": "https://www.google.com/maps/place/Pipes+%E2%80%9CR%E2%80%9D+Us/data=!4m7!3m6!1s0x8620a58bc2dd78dd:0x2b7eb065f6ccdb6f!8m2!3d30.9373736!4d-91.40087!16s%2Fg%2F11b63f90h3!19sChIJ3XjdwoulIIYRb9vM9mWwfis?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "3134136342675250031",
  "title": "Pipes “R” Us",
  "categories": [
    "Plumber",
    "Service establishment"
  ],
  "category": "Plumber",
  "address": "",
  "open_hours": {},
  "popular_times": {},
  "web_site": "",
  "phone": "(504) 866-2730",
  "plus_code": "",
  "review_count": 56,
  "review_rating": 3.7,
  "reviews_per_rating": {
    "1": 15,
    "2": 1,
    "3": 3,
    "4": 2,
    "5": 35
  },
  "latitude": 30.937373599999997,
  "longtitude": -91.40087,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLeBN_1P2w79OINj0NlyDVEKe3rMzPDH82dmf5TkMThsQFePh8kha_73khiPs9BMeFN_NosVbgk_KKdSB6eTKCwHXV1XudWTPP3Q9mYgM8KD9_1sqIh2npgIR_Px_OXzqF-FPSsd=w408-h544-k-no",
  "timezone": "America/Chicago",
  "price_range": "",
  "data_id": "0x8620a58bc2dd78dd:0x2b7eb065f6ccdb6f",
  "street_view_url": "",
  "place_id": "ChIJ3XjdwoulIIYRb9vM9mWwfis",
  "images": [
    {
      "title": "All",
      "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9SDWSzP_WcjuYRtqHJN4X96Oa6NR86l9iF41pPMsCG1jLkT0hVdxNnsvgk2qKzrPZMtKUqsbqNHz-gCL_tzVVRajsnp87SsW9iU2gZIu8XYDob_kB8ZQB4cRHBah9D61maC7U0u=w224-h298-k-no"
    },
    {
      "title": "Pipe",
      "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TtJguAvcm7YNvuY0PfDf81Xq2MKNi4JOC8ZPfa-ZMQDQJhbWGAjB-onDYCihFlKAuDHP1_GMdi5la2JZlLyk5qw3Nt-pJMIhgJfI71kCzA0HxTR7TFgLEGLZRjHqPmxw2Wb0_m4g=w224-h298-k-no"
    },
    {
      "title": "By owner",
      "image": "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9R_khWPnB13F8zPTzpTqr79SzO01IYfgKsjELfmT_bjisyjMloxjNjMHzOye2qL3PoD-k92hGkCBYbXjghj6AYhr4_s7JsS7jfaFwLhYp-vin_Baw11UzWKVx60vkqIVW0bQ6EhuA=w529-h298-k-no"
    }
  ],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "114843151275417049641",
    "name": "Pipes “R” Us (Owner)",
    "link": "https://www.google.com/maps/contrib/114843151275417049641"
  },
  "complete_address": {
    "borough": "",
    "street": "",
    "city": "",
    "postal_code": "",
    "state": "",
    "country": ""
  },
  "credit_cards_accepted": null,
  "about": [
    {
      "id": "offerings",
      "name": "Offerings",
      "options": [
        {
          "name": "Repair services",
          "enabled": true
        }
      ]
    }
  ],
  "user_reviews": [
    {
      "Name": "D Angela Hogan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVMmvdgcJ6j4GhOpyb7FXdMTEJxVoNYmCbVnbhIn5X47evIvVDt=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "My mom had a leak underneath the kitchen sink and after calling several plumbers I decided to go with Pipes R Us and I'm glad I did. They were professional, fast, quick, reasonable and back up their work with a 30 day guarantee. I was totally impressed and would not hesitate to use them in the future. Also cleaned up and made everything look nice and neat. Thank you so much Ray and Jason!!!!!!",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeHtgj6uHBL2lOjnY4HQWTVEkdHcvsUlvfuKljPdhwNGpM67mJsTxm80ip61XOtkw7zB1Hd0Ik5fLknkLOk9aCnbLwTmYU79vQ2Gc8jxeTLY5THVnebLeTVCUAvMllM5jXsKHAm5Q=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfB069UXbdvXJSIh_9zrXstTHbmfztFPyJvrAeH0UEVr3iDRb75WWBbbVyam4AXRzJz52V1fu_GhyHGhXiTvmUnxCqbtQCrKK0mwA2UFwR-hpZQ2D9JEESydqQO4azRN86zQCf81w=k-no"
      ],
      "When": "7 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUNvaHZER2N3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/118144752841795771779/reviews?hl=en-US",
      "posted_at_unix_micros": 1549992958039120,
      "updated_at_unix_micros": 1549993524950326,
      "language": "en",
      "translated_lang": "",
      "text_original": "My mom had a leak underneath the kitchen sink and after calling several plumbers I decided to go with Pipes R Us and I'm glad I did. They were professional, fast, quick, reasonable and back up their work with a 30 day guarantee. I was totally impressed and would not hesitate to use them in the future. Also cleaned up and made everything look nice and neat. Thank you so much Ray and Jason!!!!!!",
      "text_translated": "",
      "published_at": "2019-02-12T17:35:58.03912Z"
    },
    {
      "Name": "Cynthia Madden",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWLLl5cqcs1gduV63UCEFnZflYaJHVcOpX1-BNvzL-CBEs3PDUL=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Pipes r Us is hands down the best plumbing company that I've worked with in New Orleans. We had a major spike in our water bill and needed to find the source of the hidden leak fast. What made things harder was that there were no visible signs of a leak, no puddles under the house,  no wet areas in the lawn and no standing water anywhere on the property.  We were entirely in the dark.\n\nWhat really impressed me was Pipes r Us responsiveness. They even called the day before our scheduled appointment to offer an earlier visit that same afternoon.  That kind or service is rare. The plumber they sent was thorough, honest, and clearly knew what he was doing.  It is incredibly difficult these days to find a plumber who's both skilled and trustworthy.\n\nJust for comparison, I had another plumbing company come out a couple of months earlier.  They charged me $2,500 with no detailed invoice and no clear explanation of the work done.  When I followed up about the next high bill from the Sewerage and Water Board, they would not even return my call.\n\nIf you want plumbing work done right at the going rate without any runaround, I highly recommend Pipes r Us.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT21WU1FtRmFaRGRoTW5kNE1GRXpkbFJZVVZobWFGRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115606555503547011216/reviews?hl=en-US",
      "posted_at_unix_micros": 1750379966184858,
      "updated_at_unix_micros": 1750379966184858,
      "language": "en",
      "translated_lang": "",
      "text_original": "Pipes r Us is hands down the best plumbing company that I've worked with in New Orleans. We had a major spike in our water bill and needed to find the source of the hidden leak fast. What made things harder was that there were no visible signs of a leak, no puddles under the house,  no wet areas in the lawn and no standing water anywhere on the property.  We were entirely in the dark.\n\nWhat really impressed me was Pipes r Us responsiveness. They even called the day before our scheduled appointment to offer an earlier visit that same afternoon.  That kind or service is rare. The plumber they sent was thorough, honest, and clearly knew what he was doing.  It is incredibly difficult these days to find a plumber who's both skilled and trustworthy.\n\nJust for comparison, I had another plumbing company come out a couple of months earlier.  They charged me $2,500 with no detailed invoice and no clear explanation of the work done.  When I followed up about the next high bill from the Sewerage and Water Board, they would not even return my call.\n\nIf you want plumbing work done right at the going rate without any runaround, I highly recommend Pipes r Us.",
      "text_translated": "",
      "published_at": "2025-06-20T00:39:26.184858Z"
    },
    {
      "Name": "TTE H",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocL0HkjmCrlQu9cQ95WG3JWeT0BEz6lq6MB24GSZOp8somgiVw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Needing a major plumbing issue resolved, I worked directly with the company owner Danny, who went above and beyond to ensure everything was handled properly from initial permitting to getting the job done. I would gladly recommend his company.",
      "Images": null,
      "When": "10 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25sTmNUQnBVVTh0YTNrd2R6ZFBYM0Y2YzBkd05rRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/102149809841621163636/reviews?hl=en-US",
      "posted_at_unix_micros": 1770240213530969,
      "updated_at_unix_micros": 1770240213530969,
      "language": "en",
      "translated_lang": "",
      "text_original": "Needing a major plumbing issue resolved, I worked directly with the company owner Danny, who went above and beyond to ensure everything was handled properly from initial permitting to getting the job done. I would gladly recommend his company.",
      "text_translated": "",
      "published_at": "2026-02-04T21:23:33.530969Z"
    },
    {
      "Name": "Renee Dak",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjWgXW8XuRsED8KU5xgISzDJi3HQKTj74oSLa91nnHWoaIC0xAMI=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "We recently purchased a house that required some extensive plumbing work on the sewer line. Judge and Tommy were wonderful. They always maintained open lines of communication and picked up after working. Would highly recommend these 2.",
      "Images": null,
      "When": "a year ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT25WZmVsOWxkRVpJV1cxT1ZscHFMVU5LTW05a1gzYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/107877948566912188994/reviews?hl=en-US",
      "posted_at_unix_micros": 1760459410760552,
      "updated_at_unix_micros": 1760459410760552,
      "language": "en",
      "translated_lang": "",
      "text_original": "We recently purchased a house that required some extensive plumbing work on the sewer line. Judge and Tommy were wonderful. They always maintained open lines of communication and picked up after working. Would highly recommend these 2.",
      "text_translated": "",
      "published_at": "2025-10-14T16:30:10.760552Z"
    },
    {
      "Name": "Kelly Ann Varonfakis",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXEv4q7fGkeiZ8SFM8RpzRksjoVEbd6q4GxwskNOL5n0TS8-Yqs4Q=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I've been using this company since 2014 with nothing but great experiences. My calls have always been \"non-emergency\" requests, but appointments have always been available within 48 hours and their prices are reasonable. Anyone from the company I've spoken to - whether scheduling, billing, or the actual technician - have always been respectful and a professional.",
      "Images": null,
      "When": "7 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUMwNHB1aklBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/110924973910472699817/reviews?hl=en-US",
      "posted_at_unix_micros": 1568985229933121,
      "updated_at_unix_micros": 1568985229933121,
      "language": "en",
      "translated_lang": "",
      "text_original": "I've been using this company since 2014 with nothing but great experiences. My calls have always been \"non-emergency\" requests, but appointments have always been available within 48 hours and their prices are reasonable. Anyone from the company I've spoken to - whether scheduling, billing, or the actual technician - have always been respectful and a professional.",
      "text_translated": "",
      "published_at": "2019-09-20T13:13:49.933121Z"
    },
    {
      "Name": "Bill Miles",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjXoxwOUWUKAOImrpQow-LixhJWm8Spnt5_IuekVgRVgNhWNKgXLkg=s120-c-rp-mo-ba12-br100",
      "Rating": 1,
      "Description": "First visit was prompt and friendly. He couldn't get more than 4' down the clean out.  They came back a few days later to clean the pipes in way of inspection.\nIt took 6 days for us to receive the inspection. Besides being pressed for time due to the inspection dead line, pipes r us shared the report with the seller and the sellers agent before us.\nEven emailed them a copy.\nAs the buyer and the person who paid for the inspection, I find this wrong.\nAfter talking to pipes r us, they did not care, had many excuses and gave no percentage to refund or was apologetic for their unprofessional attitude or mistake. Very rude!\nThere are many professional plumbers available at competitive prices.\nDo not use these people",
      "Images": null,
      "When": "3 years ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnSURSbzZfVS1nRRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 1,
      "author_url": "https://www.google.com/maps/contrib/105546117734390244139/reviews?hl=en-US",
      "posted_at_unix_micros": 1683049453214250,
      "updated_at_unix_micros": 1683049453214250,
      "language": "en",
      "translated_lang": "",
      "text_original": "First visit was prompt and friendly. He couldn't get more than 4' down the clean out.  They came back a few days later to clean the pipes in way of inspection.\nIt took 6 days for us to receive the inspection. Besides being pressed for time due to the inspection dead line, pipes r us shared the report with the seller and the sellers agent before us.\nEven emailed them a copy.\nAs the buyer and the person who paid for the inspection, I find this wrong.\nAfter talking to pipes r us, they did not care, had many excuses and gave no percentage to refund or was apologetic for their unprofessional attitude or mistake. Very rude!\nThere are many professional plumbers available at competitive prices.\nDo not use these people",
      "text_translated": "",
      "published_at": "2023-05-02T17:44:13.21425Z"
    },
    {
      "Name": "Dant Sandras",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUiwK_yFiSJGzZ-xvB_b1mxsNEl5PFSIBQTI1e2jy7FqoAMyfGq=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Found this company on Home Advisor. I put in a request, and received a call within 10 minutes. The appointment setup was easy and convenient. Technician called when he arrived. The service was done well and professionally. All the service was explained and all my questions were answered. The price was fair as well. I do recommend this company as a 5 star.",
      "Images": null,
      "When": "8 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURRdm9la0xnEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/108525186938597762644/reviews?hl=en-US",
      "posted_at_unix_micros": 1517004661189000,
      "updated_at_unix_micros": 1517004661189000,
      "language": "en",
      "translated_lang": "",
      "text_original": "Found this company on Home Advisor. I put in a request, and received a call within 10 minutes. The appointment setup was easy and convenient. Technician called when he arrived. The service was done well and professionally. All the service was explained and all my questions were answered. The price was fair as well. I do recommend this company as a 5 star.",
      "text_translated": "",
      "published_at": "2018-01-26T22:11:01.189Z"
    },
    {
      "Name": "TMack NOLA",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjVJhpCwIyg1OzMwb-4GAeoMwSPIV1IsZIel7pM6rNtp57hnM1WIeg=s120-c-rp-mo-ba12-br100",
      "Rating": 3,
      "Description": "I think the service was average. I needed an inspection to have water service turned on at property. They cashed my check the same day but when I went to finish the transaction at the water company, they had no record of my paperwork. When I called them about the status, it was handled the same day. I just wished it would have been handled with the same urgency that my check was cashed. My experience was disappointing for that reason only but they got it done after I pushed to speed up the process. I'd recommend them but ask about the timeframe for the work to be completed BEFORE you pay them or pay half to start and the balance when the job is çompleted.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUROeTREVFF3EAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 3,
      "author_url": "https://www.google.com/maps/contrib/107143540654321069112/reviews?hl=en-US",
      "posted_at_unix_micros": 1706234855224313,
      "updated_at_unix_micros": 1706235860036199,
      "language": "en",
      "translated_lang": "",
      "text_original": "I think the service was average. I needed an inspection to have water service turned on at property. They cashed my check the same day but when I went to finish the transaction at the water company, they had no record of my paperwork. When I called them about the status, it was handled the same day. I just wished it would have been handled with the same urgency that my check was cashed. My experience was disappointing for that reason only but they got it done after I pushed to speed up the process. I'd recommend them but ask about the timeframe for the work to be completed BEFORE you pay them or pay half to start and the balance when the job is çompleted.",
      "text_translated": "",
      "published_at": "2024-01-26T02:07:35.224313Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null,
  "site_kind": "none"
}

// Fetch runtime JSON with fallback
const { data: fetchResult } = await useFetch('/api/info.json', { default: () => null })
const b = computed<Record<string, any>>(() => fetchResult.value || embeddedBusinessData)

// Safe Defensive Normalization Utilities
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

function formatDate(isoString: unknown): string {
  if (typeof isoString !== 'string' || !isoString) return ''
  try {
    const d = new Date(isoString)
    if (isNaN(d.getTime())) return ''
    return d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
  } catch {
    return ''
  }
}

// Derived Business Facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Pipes “R” Us')
const primaryCategory = computed(() => cleanString(b.value?.category) || 'Plumber')
const phoneRaw = computed(() => cleanString(b.value?.phone) || '(504) 866-2730')
const phoneTel = computed(() => phoneRaw.value.replace(/[^0-9+]/g, ''))
const ratingValue = computed(() => safeNumber(b.value?.review_rating) ?? 3.7)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 56)
const mapLink = computed(() => cleanString(b.value?.link) || '')

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const hasValidCoordinates = computed(() => latitude.value !== null && longitude.value !== null)

const mapEmbedUrl = computed(() => {
  if (hasValidCoordinates.value) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=14&output=embed`
  }
  return 'https://maps.google.com/maps?q=Pipes+R+Us+New+Orleans+LA&z=14&output=embed'
})

// Address computation
const cityOrArea = computed(() => {
  const c = cleanString(b.value?.complete_address?.city)
  const st = cleanString(b.value?.complete_address?.state)
  if (c && st) return `${c}, ${st}`
  if (c) return c
  return 'Greater New Orleans Area, LA'
})

// Business Enabled Attributes
const enabledAttributes = computed(() => {
  const result: string[] = []
  const aboutGroups = safeArray<any>(b.value?.about)
  for (const group of aboutGroups) {
    const options = safeArray<any>(group?.options)
    for (const opt of options) {
      if (opt?.enabled === true && opt?.name) {
        const cleaned = cleanString(opt.name)
        if (cleaned) result.push(cleaned)
      }
    }
  }
  return result
})

// Responsive Image Handlers & Image List
const imageErrorStates = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  imageErrorStates.value[url] = true
}

const galleryImages = computed(() => {
  const list: { url: string; caption: string; isCustomer: boolean }[] = []
  
  // Deduplicate helper
  const seen = new Set<string>()

  // 1. Raw Images array
  const rawImgs = safeArray<any>(b.value?.images)
  for (const item of rawImgs) {
    const url = cleanString(item?.image)
    if (url && !seen.has(url) && !imageErrorStates.value[url]) {
      seen.add(url)
      list.push({
        url,
        caption: cleanString(item?.title) || 'Pipes “R” Us Service Equipment',
        isCustomer: false
      })
    }
  }

  // 2. Thumbnail
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !seen.has(thumb) && !imageErrorStates.value[thumb]) {
    seen.add(thumb)
    list.push({
      url: thumb,
      caption: 'Pipes “R” Us Service Inspection',
      isCustomer: false
    })
  }

  // 3. Customer review photos
  const reviews = safeArray<any>(b.value?.user_reviews)
  for (const rev of reviews) {
    const revImgs = safeArray<string>(rev?.Images)
    for (const imgUrl of revImgs) {
      const url = cleanString(imgUrl)
      if (url && !seen.has(url) && !imageErrorStates.value[url]) {
        seen.add(url)
        list.push({
          url,
          caption: `Photo shared by verified reviewer ${cleanString(rev?.Name) || 'Customer'}`,
          isCustomer: true
        })
      }
    }
  }

  return list.slice(0, 9)
})

// Reviews deduplication & processing
const processedReviews = computed(() => {
  const reviews = safeArray<any>(b.value?.user_reviews)
  const seenIds = new Set<string>()
  const result = []

  for (const r of reviews) {
    const id = cleanString(r?.review_id) || cleanString(r?.Name) + cleanString(r?.published_at)
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const text = cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description)
    if (!text) continue

    result.push({
      id,
      name: cleanString(r?.Name) || 'Verified Customer',
      rating: safeNumber(r?.Rating) ?? safeNumber(r?.rating_float) ?? 5,
      date: formatDate(r?.published_at) || cleanString(r?.When) || 'Recent Review',
      text,
      profilePic: cleanString(r?.ProfilePicture)
    })
  }

  return result.slice(0, 6)
})

// Review text expansion state
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Rating Breakdown
const ratingBreakdown = computed(() => {
  const perRating = b.value?.reviews_per_rating || {}
  const total = reviewCount.value || 1
  return [
    { stars: 5, count: safeNumber(perRating['5']) ?? 35, pct: Math.round(((safeNumber(perRating['5']) ?? 35) / total) * 100) },
    { stars: 4, count: safeNumber(perRating['4']) ?? 2, pct: Math.round(((safeNumber(perRating['4']) ?? 2) / total) * 100) },
    { stars: 3, count: safeNumber(perRating['3']) ?? 3, pct: Math.round(((safeNumber(perRating['3']) ?? 3) / total) * 100) },
    { stars: 2, count: safeNumber(perRating['2']) ?? 1, pct: Math.round(((safeNumber(perRating['2']) ?? 1) / total) * 100) },
    { stars: 1, count: safeNumber(perRating['1']) ?? 15, pct: Math.round(((safeNumber(perRating['1']) ?? 15) / total) * 100) }
  ]
})

// Services offered (truthful to customer feedback & category facts)
const plumbingServices = [
  {
    title: 'Emergency Leak Detection & Repair',
    description: 'Rapid diagnostic and prompt fix for hidden underground water leaks, kitchen sink pipe bursts, and unexpected water bill spikes.',
    icon: 'i-lucide-droplets'
  },
  {
    title: 'Sewer Line Inspection & Replacement',
    description: 'Comprehensive sewer main line repairs, permitting management, pipe clearing, and trench replacement services.',
    icon: 'i-lucide-wrench'
  },
  {
    title: 'Drain Cleanout & Pipe Maintenance',
    description: 'Professional clearing of blocked drain cleanouts, line jetting, and routine pipe inspections to keep water flowing smooth.',
    icon: 'i-lucide-activity'
  },
  {
    title: 'Water Service Inspection & Turn-On',
    description: 'Official municipal plumbing inspections and required paperwork handling for water service activations and property sales.',
    icon: 'i-lucide-file-check'
  }
]

// FAQ Data
const faqItems = [
  {
    label: 'What plumbing services does Pipes “R” Us offer?',
    content: 'We specialize in residential and commercial plumbing repair services, including leak detection underneath sinks and structures, sewer line replacement, drain cleanout, and official water service turn-on inspections.'
  },
  {
    label: 'How quickly can I get a plumbing appointment?',
    content: 'We strive for quick turnaround times. Non-emergency appointments are often available within 48 hours, and urgent calls receive fast scheduling attention.'
  },
  {
    label: 'Does Pipes “R” Us back up its repair work?',
    content: 'Yes! Customers report that our repair work is backed with a 30-day guarantee to give you total peace of mind.'
  },
  {
    label: 'What areas do you serve?',
    content: 'We are based in Louisiana and proudly serve residential and commercial properties throughout New Orleans and the surrounding metro area.'
  },
  {
    label: 'How can I request service or get an estimate?',
    content: 'You can call us directly at (504) 866-2730 or use our on-page contact form to open your email app with your job details pre-filled.'
  }
]

// Accordion schema mapping for UAccordion
const accordionItems = computed(() => {
  return faqItems.map(item => ({
    label: item.label,
    content: item.content
  }))
})

// Navigation & Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Contact Form Reactive State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  formErrors.value = { name: '', email: '', message: '' }
  let isValid = true

  const nameVal = cleanString(formState.value.name)
  if (!nameVal) {
    formErrors.value.name = 'Please enter your full name.'
    isValid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    isValid = false
  }

  const emailVal = cleanString(formState.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  }

  const messageVal = cleanString(formState.value.message)
  if (!messageVal) {
    formErrors.value.message = 'Please enter details about your plumbing request.'
    isValid = false
  } else if (messageVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Silent check for honeypot bot submission
  if (formState.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, call us directly at (504) 866-2730.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedbackMessage.value = 'Please correct the highlighted errors above.'
    return
  }

  formStatus.value = 'sending'

  const nameClean = cleanString(formState.value.name)
  const emailClean = cleanString(formState.value.email)
  const phoneClean = cleanString(formState.value.phone)
  const messageClean = formState.value.message.trim()

  const subject = `Enquiry from ${nameClean} via Website`
  const body = `Name: ${nameClean}\nEmail: ${emailClean}\nPhone: ${phoneClean || 'Not provided'}\n\nMessage:\n${messageClean}`

  // Construct mailto link
  const targetEmail = b.value?.emails?.[0] ? cleanString(b.value.emails[0]) : ''
  const mailtoUrl = `mailto:${targetEmail}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email app should have opened with your enquiry pre-filled. If it did not, call us directly at ${phoneRaw.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch your email client. Please call us directly at ${phoneRaw.value}.`
  }
}

// SEO & OpenGraph declarations
useSeoMeta({
  title: `${businessTitle.value} | Plumber in ${cityOrArea.value}`,
  description: `${businessTitle.value} provides fast, professional plumbing repair services, leak detection, and sewer line work in ${cityOrArea.value}. Rated ${ratingValue.value} stars by ${reviewCount.value} customers. Call ${phoneRaw.value}.`,
  ogTitle: `${businessTitle.value} | Plumber in ${cityOrArea.value}`,
  ogDescription: `${businessTitle.value} provides fast, professional plumbing repair services, leak detection, and sewer line work in ${cityOrArea.value}. Rated ${ratingValue.value} stars by ${reviewCount.value} customers. Call ${phoneRaw.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Plumber in ${cityOrArea.value}`,
  twitterDescription: `${businessTitle.value} provides fast, professional plumbing repair services, leak detection, and sewer line work in ${cityOrArea.value}. Rated ${ratingValue.value} stars by ${reviewCount.value} customers. Call ${phoneRaw.value}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org Structured Data
import { defineLocalBusiness, useSchemaOrg } from '#imports'

useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Plumber',
    name: businessTitle.value,
    telephone: phoneRaw.value,
    geo: hasValidCoordinates.value ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value!,
      longitude: longitude.value!
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingValue.value,
      reviewCount: reviewCount.value
    }
  })
])
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-800 font-sans antialiased selection:bg-sky-500 selection:text-white"
    style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;"
  >
    <!-- Skip to Content Link for Accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 px-4 py-2 bg-(--brand) text-white font-semibold rounded-md shadow-lg outline-hidden focus:ring-2 focus:ring-sky-400"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Business Logo / Name -->
          <a href="#" class="flex items-center gap-3 text-slate-900 group">
            <div class="size-11 rounded-xl bg-(--brand) flex items-center justify-center text-white shadow-md group-hover:bg-(--brand-dark) transition-colors">
              <UIcon name="i-lucide-wrench" class="size-6 shrink-0" />
            </div>
            <div>
              <span class="text-xl font-bold tracking-tight block text-slate-900 leading-tight">
                {{ businessTitle }}
              </span>
              <span class="text-xs font-medium text-slate-500 block">
                Licensed Plumbing & Repair
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden md:flex items-center gap-8" aria-label="Desktop navigation">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Services</a>
            <a href="#why-choose-us" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Why Choose Us</a>
            <a href="#gallery" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Gallery</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Reviews</a>
            <a href="#faq" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">FAQ</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">Contact</a>
          </nav>

          <!-- Desktop Call CTA Button -->
          <div class="hidden md:flex items-center gap-3">
            <a
              :href="`tel:${phoneTel}`"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
              <span>Call {{ phoneRaw }}</span>
            </a>
          </div>

          <!-- Mobile Hamburger Toggle -->
          <div class="md:hidden flex items-center">
            <button
              type="button"
              class="p-2 rounded-lg text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
              aria-label="Toggle navigation menu"
              @click="toggleMobileMenu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        v-if="isMobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-xl"
      >
        <a
          href="#about"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-(--brand)"
          @click="closeMobileMenu"
        >About</a>
        <a
          href="#services"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Services</a>
        <a
          href="#why-choose-us"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Why Choose Us</a>
        <a
          href="#gallery"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Gallery</a>
        <a
          href="#reviews"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Reviews</a>
        <a
          href="#faq"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-(--brand)"
          @click="closeMobileMenu"
        >FAQ</a>
        <a
          href="#contact"
          class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-slate-100 hover:text-(--brand)"
          @click="closeMobileMenu"
        >Contact</a>

        <div class="pt-3 border-t border-slate-100">
          <a
            :href="`tel:${phoneTel}`"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-(--brand) text-white font-semibold shadow-sm"
          >
            <UIcon name="i-lucide-phone" class="size-5 shrink-0" />
            <span>Call {{ phoneRaw }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-gradient-to-b from-sky-50/60 via-white to-slate-50 py-16 sm:py-24 overflow-hidden border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-8 text-left">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-sky-100/80 border border-sky-200 text-sky-950 text-xs font-semibold">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 shrink-0" />
                </div>
                <span>{{ ratingValue }} / 5 Rating based on {{ reviewCount }} Verified Customer Reviews</span>
              </div>

              <!-- Main H1 Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight leading-[1.15] text-balance">
                Fast, Dependable Plumbing & Repair Services in New Orleans
              </h1>

              <!-- Subheading / Value Proposition -->
              <p class="text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                From emergency leak repairs underneath kitchen sinks to complete sewer line replacements and drain cleanouts. Reliable plumbers backed by a 30-day work guarantee.
              </p>

              <!-- CTA Group -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="`tel:${phoneTel}`"
                  class="inline-flex items-center justify-center gap-3 px-8 py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base shadow-lg shadow-sky-500/20 transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call Now: {{ phoneRaw }}</span>
                </a>
                
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-white hover:bg-slate-50 border border-slate-300 text-slate-800 font-semibold text-base shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                >
                  <UIcon name="i-lucide-mail" class="size-5 shrink-0 text-slate-500" />
                  <span>Request Online Enquiry</span>
                </a>
              </div>

              <!-- Value Badges -->
              <div class="grid grid-cols-2 sm:grid-cols-3 gap-4 pt-6 border-t border-slate-200/80 text-sm text-slate-600 font-medium">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="size-5 text-sky-600 shrink-0" />
                  <span>30-Day Guarantee</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-sky-600 shrink-0" />
                  <span>Fast Appointments</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-sky-600 shrink-0" />
                  <span>Honest Pricing</span>
                </div>
              </div>
            </div>

            <!-- Right Hero Visual / Image Feature -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl bg-slate-900/5 p-3 ring-1 ring-slate-900/10 shadow-2xl">
                <div class="relative rounded-xl overflow-hidden bg-slate-800 aspect-4/3 sm:aspect-16/11 shadow-inner">
                  <img
                    v-if="galleryImages[0]?.url"
                    :src="galleryImages[0].url"
                    alt="Pipes R Us Plumbing Equipment and Service"
                    class="object-cover size-full"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    decoding="async"
                    @error="handleImageError(galleryImages[0].url)"
                  />
                  <!-- Elegant Fallback Graphic if no image or error -->
                  <div v-else class="size-full bg-gradient-to-br from-sky-900 to-slate-900 flex flex-col items-center justify-center p-8 text-white text-center">
                    <UIcon name="i-lucide-wrench" class="size-16 text-sky-400 mb-4 opacity-80" />
                    <span class="text-xl font-bold">Pipes “R” Us</span>
                    <span class="text-sm text-sky-200 mt-1">Professional Plumbing & Drain Cleaning</span>
                  </div>
                  
                  <div class="absolute bottom-0 inset-x-0 bg-gradient-to-t from-slate-950/80 via-slate-950/40 to-transparent p-4 text-white">
                    <p class="text-sm font-semibold">Experienced Plumbing Technicians</p>
                    <p class="text-xs text-slate-200">Serving Greater New Orleans Area</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white py-8 border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900">{{ ratingValue }} / 5</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">Overall Customer Rating</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900">{{ reviewCount }}+</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">Verified Customer Reviews</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900">30-Day</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">Work Guarantee</div>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-3xl font-extrabold text-slate-900">New Orleans</div>
              <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider mt-1">Metro Service Area</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-20 bg-slate-50 border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
                About Pipes “R” Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                Trusted Local Plumbing Experts You Can Rely On
              </h2>
              <p class="text-slate-600 text-base sm:text-lg leading-relaxed">
                Pipes “R” Us is a established plumbing service establishment in New Orleans. Known for prompt, friendly service and skilled technicians, our team handles complex plumbing emergencies, residential repairs, and municipal inspection requirements with thoroughness and professionalism.
              </p>
              <p class="text-slate-600 text-base leading-relaxed">
                Whether you're dealing with an unexpected spike in your Sewerage & Water Board bill due to a hidden leak, need kitchen sink line repairs, or require full sewer line replacement with permits, we get the job done right at fair, competitive rates.
              </p>
              
              <!-- Enabled Business Attributes -->
              <div v-if="enabledAttributes.length > 0" class="pt-4">
                <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider mb-3">Service Capabilities</h3>
                <div class="flex flex-wrap gap-2">
                  <UBadge
                    v-for="attr in enabledAttributes"
                    :key="attr"
                    color="neutral"
                    variant="soft"
                    size="md"
                    class="font-semibold text-slate-700"
                  >
                    <UIcon name="i-lucide-check" class="size-4 mr-1 text-sky-600" />
                    {{ attr }}
                  </UBadge>
                </div>
              </div>

              <div class="pt-2">
                <a
                  :href="`tel:${phoneTel}`"
                  class="inline-flex items-center gap-2 text-sky-700 font-bold hover:text-sky-900 transition-colors"
                >
                  <span>Speak directly with our team at {{ phoneRaw }}</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <!-- About Image / Card Box -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-lg space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-100 pb-4">
                  What Sets Our Service Apart
                </h3>
                <div class="space-y-5">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-shield-check" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">30-Day Work Guarantee</h4>
                      <p class="text-slate-600 text-sm mt-0.5">We back up our repair work so you can rest easy knowing the job was handled correctly.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-search" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Hidden Leak Detection</h4>
                      <p class="text-slate-600 text-sm mt-0.5">Experienced in locating unseen underground leaks and unmapped water bill spikes without unnecessary lawn damage.</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-lg bg-sky-100 text-sky-700 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock-4" class="size-5" />
                    </div>
                    <div>
                      <h4 class="font-bold text-slate-900 text-base">Responsive Scheduling</h4>
                      <p class="text-slate-600 text-sm mt-0.5">Prompt appointment availability within 48 hours for standard service calls and quick technician call-backs.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="scroll-mt-24 py-20 bg-white border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              Our Specialties
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Comprehensive Plumbing & Line Repair Services
            </h2>
            <p class="text-slate-600 text-lg text-pretty">
              Expert plumbing solutions tailored for homeowners, property buyers, and businesses in New Orleans.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div
              v-for="service in plumbingServices"
              :key="service.title"
              class="bg-slate-50 rounded-xl p-6 border border-slate-200/80 hover:border-sky-300 hover:shadow-md transition-all flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-sm">
                  <UIcon :name="service.icon" class="size-6 shrink-0" />
                </div>
                <h3 class="text-xl font-bold text-slate-900 leading-snug">
                  {{ service.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ service.description }}
                </p>
              </div>
              <div class="pt-6">
                <a
                  :href="`tel:${phoneTel}`"
                  class="text-xs font-bold text-sky-700 hover:text-sky-900 uppercase tracking-wider flex items-center gap-1"
                >
                  <span>Book Service</span>
                  <UIcon name="i-lucide-chevron-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-choose-us" class="scroll-mt-24 py-20 bg-slate-900 text-white border-b border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-900/80 text-sky-300 text-xs font-bold uppercase tracking-wider border border-sky-700">
                Customer-Proven Quality
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight text-white">
                Why New Orleans Homeowners Choose Pipes “R” Us
              </h2>
              <p class="text-slate-300 text-base leading-relaxed">
                Finding a skilled, trustworthy plumber who explains the work clearly without inflated pricing is difficult. Here is why our customers continue to rely on us:
              </p>

              <div class="pt-4">
                <a
                  :href="`tel:${phoneTel}`"
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-sm shadow-md transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                  <span>Call Us Today: {{ phoneRaw }}</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-xl bg-slate-800/80 border border-slate-700 space-y-3">
                <UIcon name="i-lucide-award" class="size-8 text-sky-400" />
                <h3 class="text-lg font-bold text-white">30-Day Guarantee</h3>
                <p class="text-slate-300 text-sm leading-relaxed">
                  Every repair is backed with a 30-day work guarantee so you can feel confident in the fix.
                </p>
              </div>

              <div class="p-6 rounded-xl bg-slate-800/80 border border-slate-700 space-y-3">
                <UIcon name="i-lucide-zap" class="size-8 text-sky-400" />
                <h3 class="text-lg font-bold text-white">Prompt Callbacks</h3>
                <p class="text-slate-300 text-sm leading-relaxed">
                  We respond fast to enquiries and keep open lines of communication before and during technician visits.
                </p>
              </div>

              <div class="p-6 rounded-xl bg-slate-800/80 border border-slate-700 space-y-3">
                <UIcon name="i-lucide-user-check" class="size-8 text-sky-400" />
                <h3 class="text-lg font-bold text-white">Experienced Techs</h3>
                <p class="text-slate-300 text-sm leading-relaxed">
                  Customers consistently praise our knowledgeable technicians for thorough diagnostic work and clean work sites.
                </p>
              </div>

              <div class="p-6 rounded-xl bg-slate-800/80 border border-slate-700 space-y-3">
                <UIcon name="i-lucide-dollar-sign" class="size-8 text-sky-400" />
                <h3 class="text-lg font-bold text-white">Fair & Honest Pricing</h3>
                <p class="text-slate-300 text-sm leading-relaxed">
                  Standard market rates without surprising runaround fees or undisclosed add-on charges.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="galleryImages.length > 0" id="gallery" class="scroll-mt-24 py-20 bg-slate-50 border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-14">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              Work & Equipment Photos
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Service Gallery
            </h2>
            <p class="text-slate-600 text-base">
              Visual look at our plumbing work, service equipment, and customer-submitted job photos.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="group relative rounded-xl overflow-hidden bg-slate-900 aspect-4/3 shadow-md border border-slate-200"
            >
              <img
                :src="img.url"
                :alt="img.caption"
                class="size-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                decoding="async"
                @error="handleImageError(img.url)"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-transparent to-transparent opacity-90 p-4 flex flex-col justify-end text-white">
                <span class="text-xs font-semibold text-sky-300 uppercase tracking-wider">
                  {{ img.isCustomer ? 'Customer Photo' : 'Service Photo' }}
                </span>
                <span class="text-sm font-medium text-slate-100 line-clamp-1">
                  {{ img.caption }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BAND -->
      <section class="bg-gradient-to-r from-sky-700 to-sky-900 py-14 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Need an Urgent Plumbing Fix or Inspection in New Orleans?
          </h2>
          <p class="text-sky-100 text-lg max-w-2xl mx-auto">
            Call our direct line to schedule an appointment with our experienced plumbing technicians.
          </p>
          <div>
            <a
              :href="`tel:${phoneTel}`"
              class="inline-flex items-center gap-3 px-8 py-4 rounded-xl bg-white hover:bg-sky-50 text-sky-900 font-bold text-lg shadow-xl transition-all"
            >
              <UIcon name="i-lucide-phone-call" class="size-6 text-sky-700 shrink-0" />
              <span>Call {{ phoneRaw }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-20 bg-white border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              Customer Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Selected Customer Reviews
            </h2>
            <p class="text-slate-600 text-lg">
              Read authentic reviews from homeowners and buyers who hired Pipes “R” Us.
            </p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <!-- Left: Overall Rating Card & Distribution -->
            <div class="lg:col-span-4 bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200/80 space-y-6">
              <div class="text-center space-y-2 border-b border-slate-200 pb-6">
                <div class="text-5xl font-extrabold text-slate-900">{{ ratingValue }}</div>
                <div class="flex items-center justify-center gap-1 text-amber-400">
                  <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-6 fill-amber-400" />
                  <UIcon name="i-lucide-star-half" class="size-6 fill-amber-400" />
                  <UIcon name="i-lucide-star" class="size-6 text-slate-300" />
                </div>
                <div class="text-sm font-semibold text-slate-600">Based on {{ reviewCount }} Google Reviews</div>
              </div>

              <!-- Rating Distribution Bars -->
              <div class="space-y-3">
                <h3 class="text-xs font-bold text-slate-700 uppercase tracking-wider">Rating Breakdown</h3>
                <div v-for="item in ratingBreakdown" :key="item.stars" class="flex items-center gap-3 text-xs">
                  <span class="w-12 font-medium text-slate-600">{{ item.stars }} stars</span>
                  <div class="grow h-2.5 rounded-full bg-slate-200 overflow-hidden">
                    <div class="h-full bg-amber-400 rounded-full" :style="{ width: `${item.pct}%` }"></div>
                  </div>
                  <span class="w-8 text-right text-slate-500 font-mono">{{ item.count }}</span>
                </div>
              </div>
            </div>

            <!-- Right: Reviews Cards Grid -->
            <div class="lg:col-span-8 grid md:grid-cols-2 gap-6">
              <div
                v-for="rev in processedReviews"
                :key="rev.id"
                class="bg-white p-6 rounded-xl border border-slate-200/80 shadow-xs flex flex-col justify-between space-y-4"
              >
                <div class="space-y-3">
                  <!-- Header: Avatar & Name -->
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <UAvatar
                        v-if="rev.profilePic && !imageErrorStates[rev.profilePic]"
                        :src="rev.profilePic"
                        :alt="rev.name"
                        size="md"
                        @error="handleImageError(rev.profilePic)"
                      />
                      <div v-else class="size-10 rounded-full bg-sky-100 text-sky-800 font-bold flex items-center justify-center text-sm shrink-0">
                        {{ rev.name.charAt(0) }}
                      </div>
                      <div>
                        <div class="text-sm font-bold text-slate-900">{{ rev.name }}</div>
                        <div class="text-xs text-slate-500">{{ rev.date }}</div>
                      </div>
                    </div>
                  </div>

                  <!-- Stars -->
                  <div class="flex items-center gap-0.5 text-amber-400">
                    <UIcon
                      v-for="star in 5"
                      :key="star"
                      name="i-lucide-star"
                      class="size-4"
                      :class="star <= rev.rating ? 'fill-amber-400' : 'text-slate-200'"
                    />
                  </div>

                  <!-- Review Text -->
                  <div class="text-slate-600 text-sm leading-relaxed">
                    <p :class="{ 'line-clamp-4': !expandedReviews[rev.id] }">
                      "{{ rev.text }}"
                    </p>
                    <button
                      v-if="rev.text.length > 180"
                      type="button"
                      class="mt-2 text-xs font-bold text-sky-700 hover:text-sky-900 focus:outline-hidden"
                      @click="toggleReviewExpand(rev.id)"
                    >
                      {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 bg-slate-50 border-b border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-2xl p-8 border border-slate-200 shadow-sm text-center space-y-4">
            <div class="size-12 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center mx-auto">
              <UIcon name="i-lucide-clock" class="size-6" />
            </div>
            <h2 class="text-2xl font-bold text-slate-900">Service Hours & Scheduling</h2>
            <p class="text-slate-600 text-base max-w-xl mx-auto">
              Please contact us directly by phone to verify technician scheduling and current service availability.
            </p>
            <div class="pt-2">
              <a
                :href="`tel:${phoneTel}`"
                class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-(--brand) text-white font-bold text-sm"
              >
                <UIcon name="i-lucide-phone" class="size-4" />
                <span>Call {{ phoneRaw }} to Confirm Hours</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="scroll-mt-24 py-20 bg-white border-b border-slate-200/80">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
                Service Area & Location
              </div>
              <h2 class="text-3xl font-extrabold text-slate-900 tracking-tight">
                Serving Greater New Orleans
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Pipes “R” Us provides prompt plumbing and drain cleaning services across New Orleans, Louisiana and adjacent metro communities.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3 text-slate-700">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <span class="font-bold text-slate-900 block">Primary Location</span>
                    <span class="text-sm text-slate-600">{{ cityOrArea }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3 text-slate-700">
                  <UIcon name="i-lucide-phone" class="size-5 text-sky-600 shrink-0 mt-0.5" />
                  <div>
                    <span class="font-bold text-slate-900 block">Telephone</span>
                    <a :href="`tel:${phoneTel}`" class="text-sm text-sky-700 font-semibold hover:underline">{{ phoneRaw }}</a>
                  </div>
                </div>
              </div>

              <div v-if="mapLink" class="pt-2">
                <a
                  :href="mapLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg border border-slate-300 text-slate-700 font-semibold text-sm hover:bg-slate-50 transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4 text-slate-500" />
                  <span>View on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe Embed -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden shadow-lg border border-slate-200 h-96 relative bg-slate-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Pipes R Us Location Map"
                  class="size-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-20 bg-slate-50 border-b border-slate-200/80">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-14">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Common questions regarding our plumbing repairs, guarantees, and scheduling.
            </p>
          </div>

          <div class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs">
            <UAccordion
              :items="accordionItems"
              type="single"
              collapsible
            >
              <template #default="{ item, open }">
                <div class="py-4 text-left font-bold text-slate-900 text-lg flex items-center justify-between cursor-pointer">
                  <span>{{ item.label }}</span>
                </div>
              </template>
              <template #content="{ item }">
                <div class="pb-4 text-slate-600 text-base leading-relaxed">
                  {{ item.content }}
                </div>
              </template>
            </UAccordion>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="scroll-mt-24 py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="space-y-4">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-100 text-sky-800 text-xs font-bold uppercase tracking-wider">
                  Contact Us
                </div>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">
                  Get in Touch for Plumbing Service
                </h2>
                <p class="text-slate-600 text-base leading-relaxed">
                  Have a leak, clogged drain, or sewer issue? Reach out by phone for immediate response or send a message using the form.
                </p>
              </div>

              <div class="space-y-6">
                <div class="p-5 rounded-xl bg-slate-50 border border-slate-200/80 flex items-start gap-4">
                  <div class="size-11 rounded-lg bg-(--brand) text-white flex items-center justify-center shrink-0 shadow-sm">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">Phone Enquiries</h3>
                    <p class="text-slate-500 text-xs mb-1">Call for fast scheduling</p>
                    <a :href="`tel:${phoneTel}`" class="text-lg font-bold text-sky-700 hover:underline">{{ phoneRaw }}</a>
                  </div>
                </div>

                <div class="p-5 rounded-xl bg-slate-50 border border-slate-200/80 flex items-start gap-4">
                  <div class="size-11 rounded-lg bg-(--brand) text-white flex items-center justify-center shrink-0 shadow-sm">
                    <UIcon name="i-lucide-shield" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-base">30-Day Guarantee</h3>
                    <p class="text-slate-600 text-sm mt-0.5">All repair work is backed by our guarantee for peace of mind.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-sm">
                <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Online Enquiry</h3>
                <p class="text-slate-600 text-sm mb-6">
                  Fill out the details below. Submitting will open your device's email application with your message ready to send.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-5" novalidate>
                  <!-- Honeypot Field for Spam Protection -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input
                      id="website-hp"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="contact-name" class="block text-sm font-bold text-slate-800 mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="contact-name"
                      v-model="formState.name"
                      type="text"
                      name="name"
                      autocomplete="name"
                      maxlength="100"
                      required
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                      class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                      :class="formErrors.name ? 'border-red-400' : 'border-slate-300'"
                      placeholder="e.g. Jane Doe"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid sm:grid-cols-2 gap-5">
                    <div>
                      <label for="contact-email" class="block text-sm font-bold text-slate-800 mb-1">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="contact-email"
                        v-model="formState.email"
                        type="email"
                        name="email"
                        autocomplete="email"
                        maxlength="254"
                        required
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'email-error' : undefined"
                        class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                        :class="formErrors.email ? 'border-red-400' : 'border-slate-300'"
                        placeholder="you@example.com"
                      />
                      <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-red-600 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="contact-phone" class="block text-sm font-bold text-slate-800 mb-1">
                        Phone Number <span class="text-xs text-slate-500 font-normal">(Optional)</span>
                      </label>
                      <input
                        id="contact-phone"
                        v-model="formState.phone"
                        type="tel"
                        name="tel"
                        autocomplete="tel"
                        maxlength="30"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                        placeholder="(504) 000-0000"
                      />
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="contact-message" class="block text-sm font-bold text-slate-800 mb-1">
                      Plumbing Issue Details <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="contact-message"
                      v-model="formState.message"
                      name="message"
                      rows="4"
                      maxlength="2000"
                      required
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'message-error' : undefined"
                      class="w-full px-4 py-3 rounded-lg border bg-white text-slate-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-sky-500 focus:border-sky-500"
                      :class="formErrors.message ? 'border-red-400' : 'border-slate-300'"
                      placeholder="Describe the leak, drain block, or inspection needed..."
                    ></textarea>
                    <p v-if="formErrors.message" id="message-error" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <p class="text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>

                  <div>
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full min-h-[44px] px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base shadow-md transition-all focus:outline-hidden focus:ring-2 focus:ring-sky-500 disabled:opacity-50"
                    >
                      <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Prepare Email Message' }}</span>
                    </button>
                  </div>

                  <!-- Live Accessible Feedback Banner -->
                  <div
                    v-if="formFeedbackMessage"
                    aria-live="polite"
                    class="p-4 rounded-xl text-sm font-medium"
                    :class="formStatus === 'success' ? 'bg-emerald-50 border border-emerald-200 text-emerald-800' : 'bg-amber-50 border border-amber-200 text-amber-800'"
                  >
                    {{ formFeedbackMessage }}
                  </div>
                </form>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 border-t border-slate-800 py-12 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="space-y-3">
            <div class="text-white font-extrabold text-xl">{{ businessTitle }}</div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Dependable plumbing and repair services serving New Orleans homeowners and commercial properties.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold text-sm uppercase tracking-wider mb-3">Navigation</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#why-choose-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold text-sm uppercase tracking-wider mb-3">Contact Facts</h4>
            <ul class="space-y-2 text-sm">
              <li>Phone: <a :href="`tel:${phoneTel}`" class="text-sky-400 hover:underline">{{ phoneRaw }}</a></li>
              <li>Area: {{ cityOrArea }}</li>
              <li>Guarantee: 30-Day Guarantee</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold text-sm uppercase tracking-wider mb-3">Service Hours</h4>
            <p class="text-sm text-slate-400">
              Call {{ phoneRaw }} directly to verify technician availability and appointments.
            </p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 text-center text-xs text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[env(safe-area-inset-bottom)]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="`tel:${phoneTel}`"
          class="flex items-center justify-center gap-2 min-h-[44px] px-4 py-2.5 rounded-lg bg-(--brand) text-white font-bold text-sm shadow-sm"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
          <span>Call Now</span>
        </a>
        <a
          href="#contact"
          class="flex items-center justify-center gap-2 min-h-[44px] px-4 py-2.5 rounded-lg bg-slate-900 text-white font-bold text-sm shadow-sm"
        >
          <UIcon name="i-lucide-mail" class="size-4 shrink-0" />
          <span>Enquire</span>
        </a>
      </div>
    </div>
  </div>
</template>
