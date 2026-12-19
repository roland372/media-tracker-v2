<template>
	<StatsComponent
		:media-type="EMediaType.BOOK"
		:progress="progress"
		:status="status"
		:stats="stats"
		:total-days="totalDays"
	/>
	<MediaTable
		v-if="displayFlag === 'table'"
		:media="filteredBooks"
		:media-type="EMediaType.BOOK"
		title="All Books"
	>
		<DisplayFilterSearchPanel
			@display="handleChangeDisplayFlag"
			@filter="handleBookFilter"
			@filter-favourites="handleFavouritesFilter"
			@filter-updated-at-range="handleUpdatedAtRange"
			@search="handleBookSearch"
			@sort="handleBookSort"
			:display-flag="displayFlag"
			:favourites-filter="favouritesFilter"
			:media-status="status"
			:media-type="EMediaType.BOOK"
			:search-term="searchTerm"
			:sort-fields="sortFields"
			:sorting-options="sortingOptions"
			:selected-statuses="bookStatuses"
			:updated-at-range="updatedAtRange"
		/>
	</MediaTable>
	<MediaComponent
		v-if="displayFlag === 'grid'"
		all-media
		:media="filteredBooks"
		:media-type="EMediaType.BOOK"
		title="All Books"
	>
		<DisplayFilterSearchPanel
			@display="handleChangeDisplayFlag"
			@filter="handleBookFilter"
			@filter-favourites="handleFavouritesFilter"
			@filter-updated-at-range="handleUpdatedAtRange"
			@search="handleBookSearch"
			@sort="handleBookSort"
			:display-flag="displayFlag"
			:favourites-filter="favouritesFilter"
			:media-status="status"
			:media-type="EMediaType.BOOK"
			:search-term="searchTerm"
			:sort-fields="sortFields"
			:sorting-options="sortingOptions"
			:selected-statuses="bookStatuses"
			:updated-at-range="updatedAtRange"
		/>
	</MediaComponent>
	<MediaComponent
		:media="orderBy(books, ['updatedAt'], ['desc']).slice(0, 20)"
		:media-type="EMediaType.BOOK"
		title="Recent Books"
	/>
	<MediaComponent
		:media-type="EMediaType.BOOK"
		:media="
			orderBy(
				filter(books, { favourites: true }),
				[(book: TBook) => book.title.toLowerCase()],
				['asc']
			)
		"
		title="Favourite Books"
	/>
</template>
<script setup lang="ts">
import DisplayFilterSearchPanel from '@/components/media/DisplayFilterSearchPanel.vue';
import MediaComponent from '@/components/media/MediaComponent.vue';
import MediaTable from '@/components/media/MediaTable.vue';
import StatsComponent from '@/components/media/StatsComponent.vue';
import { useBooksStore } from '@/stores/useBooksStore';
import { useMediaPageFilters } from '@/composables/useMediaPageFilters';
import {
	EBookStatus,
	EMediaType,
	TBook,
	TDateRange,
	TSortingOptions,
	TMediaStatus,
} from '@/types';
import {
	calculatePercentage,
	filterMediaStatus,
	getProgressItems,
	round,
	sortBy,
	advancedSearch,
	isWithinDateRange,
} from '@/utils/mediaUtils';
import { filter, orderBy } from 'lodash';
import { storeToRefs } from 'pinia';
import { computed } from 'vue';

const booksStore = useBooksStore();
const { books } = storeToRefs(booksStore);

const {
	displayFlag,
	searchTerm,
	selectedStatuses: bookStatuses,
	updatedAtRange,
	sortingOptions,
	favouritesFilter,
} = useMediaPageFilters(EMediaType.BOOK, {
	sortField: 'title',
});

const sortFields = [
	{
		label: 'Author',
		value: 'author',
	},
	{
		label: 'Genre',
		value: 'genre',
	},
	{
		label: 'Pages',
		value: 'pages',
	},
	{
		label: 'Status',
		value: 'status',
	},
	{
		label: 'Title',
		value: 'title',
	},
];

const handleFavouritesFilter = (
	filterValue: 'all' | 'favourites' | 'non-favourites'
) => {
	favouritesFilter.value = filterValue;
};

const favourites = computed(
	() => filteredBooks.value.filter(books => books.favourites).length
);

const filteredBooks = computed(() => {
	const flagConfigs: Array<{ field: keyof TBook; flag: string }> = [
		{ field: 'title', flag: 't:' },
		{ field: 'author', flag: 'a:' },
		{ field: 'updatedAt', flag: 'y:' },
	];

	const additionalFilters = (el: TBook) => {
		const statusMatch =
			bookStatuses.value.length === 0 ||
			!bookStatuses.value.includes(el.status as TMediaStatus);
		const updatedAtMatch = isWithinDateRange(
			el.updatedAt,
			updatedAtRange.value
		);

		const favouritesMatch =
			favouritesFilter.value === 'favourites'
				? el.favourites
				: favouritesFilter.value === 'non-favourites'
					? !el.favourites
					: true;

		return statusMatch && favouritesMatch && updatedAtMatch;
	};

	const filteredItems = advancedSearch(
		books.value,
		searchTerm.value,
		flagConfigs,
		additionalFilters
	);

	const sortedBooks = orderBy(
		filteredItems,
		[book => sortBy(book, sortingOptions.value.sortField as keyof TBook)],
		[sortingOptions.value.sortOrder]
	);

	return sortedBooks;
});

const totalBooks = computed(() => filteredBooks.value.length);
const totalDays = computed(() => round((totalPages.value * 1.5) / 24 / 24, 1));
const totalPages = computed(() =>
	filteredBooks.value.reduce((accumulator, object) => {
		return accumulator + object.pages;
	}, 0)
);

const reading = computed(
	() => filterMediaStatus(filteredBooks, 'reading').length
);
const completed = computed(
	() => filterMediaStatus(filteredBooks, 'completed').length
);
const onHold = computed(
	() => filterMediaStatus(filteredBooks, 'on-hold').length
);
const dropped = computed(
	() => filterMediaStatus(filteredBooks, 'dropped').length
);
const planToRead = computed(
	() => filterMediaStatus(filteredBooks, 'Plan to Read').length
);

const progress = computed(() =>
	getProgressItems(totalBooks.value, [
		{
			color: 'green',
			value: calculatePercentage(reading.value, totalBooks.value),
		},
		{
			color: 'blue',
			value: calculatePercentage(completed.value, totalBooks.value),
		},
		{
			color: 'yellow',
			value: calculatePercentage(onHold.value, totalBooks.value),
		},
		{
			color: 'red',
			value: calculatePercentage(dropped.value, totalBooks.value),
		},
		{
			color: 'white',
			value: calculatePercentage(planToRead.value, totalBooks.value),
		},
	])
);

const status = computed(() => [
	{ color: 'green', name: EBookStatus.READING, value: reading },
	{ color: 'blue', name: EBookStatus.COMPLETED, value: completed },
	{ color: 'yellow', name: EBookStatus.ON_HOLD, value: onHold },
	{ color: 'red', name: EBookStatus.DROPPED, value: dropped },
	{ color: 'white', name: EBookStatus.PLAN_TO_READ, value: planToRead },
]);
const stats = computed(() => [
	{ name: 'Total Books', value: totalBooks.value },
	{ name: 'Favourites', value: favourites },
	{ name: 'Total Pages', value: totalPages.value },
]);

const handleBookFilter = (emittedValue: TMediaStatus[]) =>
	(bookStatuses.value = emittedValue);

const handleBookSearch = (emittedValue: string) =>
	(searchTerm.value = emittedValue);

const handleBookSort = (emittedValue: TSortingOptions) =>
	(sortingOptions.value = emittedValue);
const handleUpdatedAtRange = (emittedValue: TDateRange) =>
	(updatedAtRange.value = emittedValue);

const handleChangeDisplayFlag = () => {
	if (displayFlag.value === 'table') {
		displayFlag.value = 'grid';
	} else if (displayFlag.value === 'grid') {
		displayFlag.value = 'table';
	}
};
</script>
